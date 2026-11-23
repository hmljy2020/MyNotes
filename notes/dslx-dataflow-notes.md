# DSLX 硬件数据流笔记

日期：2026-11-20

## 遇到的问题

我想找一种用数据流形式描述硬件的中间表示（IR）。在寻找这类表示时，我看到了 XLS。于是我想弄清楚，XLS 的 DSLX 和 Proc IR 怎样表达计算依赖、跨轮状态和模块间通信，以及这些描述怎样变成带寄存器和时钟的 RTL。

## 学到的解决方法与知识

我用一个例子把这几个问题串起来。两路输入进入乘加累加器 `Mac`，累加结果经深度为 4 的 FIFO 送给 `Threshold`。后者对每个结果输出一个布尔值，表示累计值是否达到 20。

```text
a_in ─┐
      ├──► Mac ── u32 ──► FIFO（深度 4）──► Threshold ── bool ──► flag_out
b_in ─┘
```

这个例子借用了官方教程中流式乘加累加器的结构。我在笔记里用 16 位无符号输入和 32 位累计值，方便追踪位宽、状态与通道。下面三个 DSLX 代码块依次放在同一个 `.x` 文件里，顶层是 `Top`。

### 1. 用普通函数描述数据通路

```dslx
#![feature(explicit_state_access)]

fn mac_step(total: u32, a: u16, b: u16) -> u32 {
    let product = (a as u32) * (b as u32);
    total + product
}
```

DSLX 是 XLS 的函数式数据流前端。普通 `fn` 由本次调用的输入计算结果。这里 `a` 和 `b` 各有 16 位，先扩到 32 位再做乘法。16 位无符号数的乘积能装进 32 位，32 位累计值溢出时按模 2³² 回绕。位宽是硬件行为的一部分。

`product` 是乘法的结果，也是加法的操作数。这个引用就在乘法和加法之间建立了一条数据依赖。互不依赖的运算可以并行。有前后依赖的运算如果能在目标时钟周期内完成，也可以被安排在同一级。普通 `fn` 可以单独作顶层，生成组合逻辑或流水线，也可以像 `mac_step` 一样在 `proc` 里复用。DSLX 的 `if`、`match` 和有界 `for` 也可以作为产生值的表达式。

### 2. 用 `proc` 描述一轮的计算、收发与状态

```dslx
proc Mac {
    a_in: chan<u16> in,
    b_in: chan<u16> in,
    result_out: chan<u32> out,
    total: u32,
}

impl Mac {
    fn new(
        a_in: chan<u16> in,
        b_in: chan<u16> in,
        result_out: chan<u32> out,
    ) -> Self {
        Self { a_in, b_in, result_out, total: u32:0 }
    }

    fn next(self) {
        let start = join();
        let (a_done, a) = recv(start, self.a_in);
        let (b_done, b) = recv(start, self.b_in);

        let old = read(self.total);
        let sum = mac_step(old, a, b);

        send(join(a_done, b_done), self.result_out, sum);
        write(self.total, sum);
    }
}
```

- `proc Mac` 声明实例的接口和状态。三条通道用来通信，`total` 是这个实例跨轮保留的状态。
- `fn new(...)` 在配置时接收通道端点，把它们保存为成员，并把 `total` 初始化为 0。成员声明中的 `a_in` 和参数列表中的 `a_in` 分别表示实例成员和构造参数。构造体里 `Self { a_in, ... }` 是 `a_in: a_in` 的同名简写。
- `fn next(self)` 是 DSLX 规定的每轮执行入口，函数体由设计者定义。`self` 表示当前实例。执行一次 `next` 就是一次逻辑轮，也叫一次 activation。普通辅助函数 `mac_step` 是这一轮中的计算步骤。

从状态机的角度，我可以用三件事来读这个 `proc`。第一轮的状态由 `new` 给出，本轮的状态由 `read` 取得，下轮的状态由 `write` 指定。再加上通道收发，就得到了完整的一轮行为。一个 `proc` 也可以只有通道和计算，比如下面的 `Threshold`。

| 内置操作 | 在例子中的含义 |
| --- | --- |
| `join()` | 生成一个没有前置 token 依赖的起始 token。 |
| `recv(token, channel)` | 从输入端取一项数据，返回新 token 和数据。通道空时会等待。 |
| `join(a_done, b_done)` | 生成依赖两个接收操作的 token，供后面的发送使用。 |
| `send(token, channel, value)` | 把值发到输出端，并返回可用于后续 I/O 排序的 token。 |
| `read(self.total)` | 读取本轮可见的状态值。第一轮读初值，之后读上一轮留下的值。 |
| `write(self.total, sum)` | 指定下一轮读取 `total` 时得到 `sum`。 |

我从代码里看到了三类依赖。**数据依赖**传递数值，例如加法要用到乘积。**token 依赖**约束 I/O 的先后，两次接收共享 `start`，所以彼此没有先后要求，发送依赖两次接收的完成。**跨轮状态依赖**让下一轮的加法使用上一轮的累计值。`sum` 这里同时作为发送的数据和下轮状态，两个用途分别由 `send` 和 `write` 表达。另一个 `proc` 可以通过通道取得发出的值。

### 3. 在配置阶段创建通道和 FIFO

```dslx
proc Threshold {
    value_in: chan<u32> in,
    flag_out: chan<bool> out,
}

impl Threshold {
    fn new(value_in: chan<u32> in, flag_out: chan<bool> out) -> Self {
        Self { value_in, flag_out }
    }

    fn next(self) {
        let (tok, value) = recv(join(), self.value_in);
        send(tok, self.flag_out, value >= u32:20);
    }
}

pub proc Top {}

impl Top {
    fn new(
        a_in: chan<u16> in,
        b_in: chan<u16> in,
        flag_out: chan<bool> out,
    ) -> Self {
        let (tx, rx) = chan<u32, u32:4>("mac_to_threshold");

        Mac::new(a_in, b_in, tx).spawn();
        Threshold::new(rx, flag_out).spawn();

        Self {}
    }

    fn next(self) {}
}
```

`chan<u32, u32:4>` 创建传输 `u32` 的通道，并配置深度 4。返回的 `tx` 和 `rx` 是同一条通道的两个端点。发送端的类型是 `chan<u32> out`，交给 `Mac.result_out`。接收端的类型是 `chan<u32> in`，交给 `Threshold.value_in`。DSLX 把方向放在端点类型里，传错端点或者在输入端调用 `send` 时可以在类型检查阶段报错。

`Top::new` 和 `.spawn()` 在配置阶段决定实例及其连线。运行时，`Mac` 和 `Threshold` 分别推进自己的 `next`。下游通过 `recv` 取值，上游通过 `send` 提供值。把 `proc` 看成逻辑模块有助于划分这些职责。生成 RTL 时，**一个 Block IR 对应一个 Verilog 模块**，实际模块层次可以查看综合前的 Block IR 或生成的 RTL。

#### 父 `proc` 保存一个子 `proc` 的输出，再转发给另一个

我接着想知道，父 `proc` 能否先存下子 `proc` A 的输出，下一轮再计算并交给 B。这里用同一个只转发数据的 `Relay` 定义创建 A 和 B 两个实例。父 `proc` 保留第一条通道的接收端 `from_a` 和第二条通道的发送端 `to_b`，并用 `saved` 保存上一轮收到的值。

```dslx
proc Parent {
    from_a: chan<u32> in,
    to_b: chan<u32> out,
    saved: u32,
}

impl Parent {
    fn new(input: chan<u32> in, output: chan<u32> out) -> Self {
        let (a_tx, from_a) = chan<u32, u32:0>("a_to_parent");
        let (to_b, b_rx) = chan<u32, u32:0>("parent_to_b");
        Relay::new(input, a_tx).spawn();  // A
        Relay::new(b_rx, output).spawn(); // B
        Self { from_a, to_b, saved: u32:0 }
    }

    fn next(self) {
        let (tok, incoming) = recv(join(), self.from_a);
        let previous = read(self.saved);
        send(tok, self.to_b, previous + u32:1);
        write(self.saved, incoming);
    }
}
```

按逻辑轮手算，A 依次发来 `7`、`11` 时，父 `proc` 先发出 `0 + 1 = 1` 并存下 `7`，再发出 `7 + 1 = 8` 并存下 `11`。`write` 把收到的值交给下一轮的 `read`，`tok` 则让每轮的 `send` 等本轮 `recv` 完成。因此第三次发送还要等下一笔输入。如果希望本轮收到的值直接参与本轮发送，就让 `send` 使用 `incoming + u32:1`。

### 4. 按逻辑轮检查输出

假设两路输入依次提供 `(2, 3)`、`(4, 5)` 和 `(1, 7)`，下面是手算的预期结果。最后一列表示下游最终收到对应累计值时的输出。

| `Mac` 轮次 | 输入 `(a, b)` | 读到的旧 `total` | 发给 FIFO 的值 | 下一轮的 `total` | `Threshold` 输出 |
| --- | --- | ---: | ---: | ---: | --- |
| 1 | `(2, 3)` | 0 | 6 | 6 | `false` |
| 2 | `(4, 5)` | 6 | 26 | 26 | `true` |
| 3 | `(1, 7)` | 26 | 33 | 33 | `true` |

如果 `a` 先到，乘加会等到对应的 `b`。如果 `Threshold` 一时没取走结果，FIFO 会按先进先出的顺序保存已经接收的值。第 2 轮的加法使用第 1 轮留下的 6，这条状态反馈就是整个累加行为的来源。

### 5. 在 Proc IR 里找节点、边和状态

下面是 `Mac` 的关键 IR 片段示意。输入提取、通道声明等细节省略。

```text
old: bits[32] = state_read(state_element=total)
product: bits[32] = umul(a_wide, b_wide)
sum: bits[32] = add(old, product)
sent: token = send(both_inputs_done, sum, channel=result_out)
update: () = next_value(state_element=total, value=sum)
```

`sum: bits[32] = add(old, product)` 定义一个 32 位的结果。`add` 是 XLS 定义的原生操作，`old` 和 `product` 是两个操作数。文本里的名字连起生产者和使用者，形成 SSA 数据流图。源码中加法用 `xls::BinOp` 和 `Op::kAdd` 表示，可以从一个节点的 `operands()` 找输入，从 `users()` 找下游使用者。同一个 `sum` 可以接到 `send` 和 `next_value`，而每次执行该节点都可以得到不同的数值。

跨轮反馈通过 `state_element=total` 来表达。第 N 轮的 `next_value` 指定第 N+1 轮的 `state_read` 会读到什么。状态的初值在 Proc IR 的状态声明里。流水寄存器的位置以及 `register_read`、`register_write` 则在后续的 Block IR 里显式呈现。

### 6. 从逻辑轮到流水级和时钟拍

我现在会分三层看时序。

| 层次 | 它给出的信息 |
| --- | --- |
| DSLX 和未调度的 Proc IR | 运算的数据依赖、I/O 的 token 依赖、跨轮状态，以及接口行为。 |
| 调度结果 | XLS 根据依赖、延迟模型和编译约束，为节点分配流水级。 |
| Block IR 和 RTL | 具体端口、寄存器、写使能，以及运行时的握手和停顿。 |

一轮可以在一级里执行，也可以跨多个时钟周期。多轮还可能在流水线上重叠，例如上一轮在加法级，下一轮已经在乘法级。下一轮的加法在真正使用 `total` 时，需要等上一轮的累计值可用。这个状态反馈会限制可达到的吞吐率。若同一轮在第 `T` 拍进入第 0 级并持续无停顿地推进，它会在第 `T+s` 拍到达第 `s` 级。实际握手时刻还要看数据和接收方是否就绪。

分在哪一级由编译器求解，也可以给它显式约束。`--clock_period_ps` 给目标时钟周期，`--pipeline_stages` 给流水级数，`--io_constraints` 约束通道操作之间相差多少级。仓库的 `custom_schedule` 在构建目标的 `codegen_args` 中包含以下设置。

```python
"pipeline_stages": "9",
"worst_case_throughput": "9",
"io_constraints": (
    "_data_in:recv:_old_state:send:0:0,"
    "_data_in:recv:_data_out:send:4:4,"
    "_data_in:recv:_activate:recv:8:8"
),
```

每条 I/O 约束的最后两个数字是允许的级差下限和上限。`4:4` 表示 `data_out` 的发送比 `data_in` 的接收晚 4 级。`8:8` 表示 `activate` 的接收晚 8 级。像 `sum` 这样的中间值如果在本级使用，就能走组合逻辑。如果后续级还要用，XLS 会在降级时按需保留该值并插入流水寄存器。

### 7. FIFO 的反压怎样落在硬件里

XLS 把流式通道的收发降成 `data`、`valid`、`ready`。数据和 `valid` 从发送方流向接收方，`ready` 从接收方返回。在时钟沿同时满足 `valid && ready` 时，该次传输才成立。

下面单独写一个 `Fifo1`，用 `(full, data)` 表示唯一的存储槽。空时走接收分支，满时走发送分支。

```dslx
#![feature(explicit_state_access)]

pub proc Fifo1 {
    data_in: chan<u32> in,
    data_out: chan<u32> out,
    slot: (bool, u32),
}

impl Fifo1 {
    fn new(data_in: chan<u32> in, data_out: chan<u32> out) -> Self {
        Self { data_in, data_out, slot: (false, u32:0) }
    }

    fn next(self) {
        let (full, data) = read(self.slot);
        let next_slot = if full {
            send(join(), self.data_out, data);
            (false, data)
        } else {
            let (_, incoming) = recv(join(), self.data_in);
            (true, incoming)
        };
        write(self.slot, next_slot);
    }
}
```

在单级、无额外 I/O 缓冲的实现里，收发所在级完成时才写入新状态。如果槽里已有 6 而下游拉低 `ready`，输出会继续提供 6，槽保持满，上游也因为输入端的 `ready` 为低而等待。下游接受 6 之后，槽腾出来，下一拍就能接收新数据。这个单槽版本逐轮交替入队和出队。

例子里的深度 4 FIFO 把相同的过程扩展到多项存储。只要还有空位，上游就能先发送，吸收一部分下游停顿。等 FIFO 无法继续接收时，才拉低上游看到的 `push_ready`。深度是容量。单项通过需要几拍还取决于旁路、端口缓冲和当时的握手。

### 8. 按问题选验证层次

| 想验证的问题 | 在哪一层看 |
| --- | --- |
| 给定两路输入，累计值和布尔输出顺序是否正确 | 运行 DSLX 的 Proc 测试，或者用 `eval_proc_main --backend=ir_interpreter` 执行 Proc IR。后者也提供 JIT 后端。 |
| 某个 IR 运算被排到了第几级 | 导出 `--output_schedule_path`，查看操作的级号。 |
| 哪些跨级值进了寄存器，或者第几拍因为反压停住 | 导出 `--output_block_ir_path` 看寄存器和端口，再用 Block IR 或 RTL 做逐拍仿真。 |

逻辑层的解释器可以在 CPU 上直接执行计算，运行时维护各 Proc 实例的状态和通道队列。这里的结果表用于功能核对。具体 FIFO 停顿、握手时刻和状态寄存器写使能，要在所选配置生成的 Block IR 或 RTL 上验证。
