# PyPTO 在昇腾 910B1 上如何启动执行器和派发图节点

日期：2026-12-09

## 遇到的问题

我此前追过一个 ReLU 如何从 Host 的提交队列（SQ）经 STARS 派到 AIV，再从 kernel 入口取指。看到 PyPTO 会用 AI CPU 判断任务依赖、向 AI Core 派活时，我一度把两次“派发”想成了同一件事：是不是 AI CPU 每解出一个就绪节点，就再往 STARS 的 SQ 塞一条任务？如果只启动一次 AI Core，起始 PC 又怎样覆盖整张图？[之前的 kernel 下发笔记](./从一次ReLU理解昇腾910B1如何下发kernel.md)

我对照的是 PyPTO 配套运行时 `simpler` 的 A2/A3 真机后端，具体到 `tensormap_and_ringbuffer` 这条路径，源码版本为 `31f9e72e`。下面的 launch 数来自 Host 代码，握手过程来自 AI CPU 和 AI Core 两端的实现。这次没有采集 910B1 的逐任务寄存器时序。

## 从 Host 数，一个算子会 launch 几次？

对一个**已经准备好的算子正常运行一次**，Host 源码里有两个 kernel launch 调用点。它们在运行时中实现，多个算子复用同一段 Host 代码。[一次运行的两个调用点](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/platform/onboard/host/device_runner.cpp#L859-L880)

| Host 提交到哪里 | 启动什么 | 在本次运行中做什么 |
|---|---|---|
| AI Core stream，1 次 | `rtKernelLaunchWithHandleV2` 启动外层执行器 kernel | 一次调用携带 `block_dim`，可以让多个核参与，各自接收并执行子任务 |
| AI CPU stream，1 次 | `rtsLaunchCpuKernel` 启动运行时的 AI CPU 调度入口 | 维护任务依赖，选择就绪工作，跟踪各核的完成状态 |

所以我只数 AIC/AIV 侧时，答案是 **1 次**；数承担这次运行的两个 kernel 时，答案是 **2 次**。即便图里有 100 个节点，只要由这一次运行承载，增加的也是设备内的子任务派发次数。若从进程冷启动开始统计，注册算子等步骤还有额外的 AI CPU launch。stream 上的同步事件也要与 kernel launch 分开计数。[AI Core 启动参数](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/common/platform/onboard/host/device_runner_base.cpp#L3350-L3364) · [AI CPU 启动调用](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/common/aicpu_loader/host/load_aicpu_op.cpp#L554-L578) · [算子注册时的额外启动](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/common/platform/onboard/host/device_runner_base.cpp#L2396-L2405)

## STARS 下发的起始 PC 指到哪里？

外层 AI Core launch 仍走之前梳理的 SQ 和 STARS 路径。设备启动描述给出或引用代码入口、参数区和 block 数。**这里的起始 PC 指向执行器 kernel。** 核从该入口启动、完成握手，随后反复检查是否收到新工作。图上某个节点的函数地址，要等这个核接单时再从子任务描述里读取。[执行器注册与启动](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/common/platform/onboard/host/device_runner_base.cpp#L3320-L3362) · [AI Core 握手与接单循环](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/runtime/tensormap_and_ringbuffer/aicore/aicore_executor.cpp#L99-L150)

“这些函数的代码是不是放在一起”是另一个问题。同一个 `ChipCallable` 的多个子函数可以打包进同一块设备内存。Runtime 为每个子函数计算各自的设备入口地址，将代码和函数表一起上传。即使内存中依次放着 A、B、C，核接到 B 时也可以直接调用 B；同一个 B 还可以用不同的输入地址处理多个 tile。**代码布局说明函数在哪里，任务依赖决定哪一次调用可以开始。** [子函数入口修正与代码上传](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/common/platform/onboard/host/device_runner_base.cpp#L2192-L2211)

## AI CPU 怎样把就绪节点交给正在运行的核？

我用一个小图来理解：A、B 可以并行，C 要读取两者的结果。在普通派发路径中，假设 AIV0 执行 A，AIV1 执行 B，最后由 AIV0 执行 C。

1. **判断就绪。** AI CPU 收到 A、B 的完成状态后，分别更新 C 的前驱完成计数。达到目标值，C 才进入 PyPTO 的软件就绪队列。AIV0 无需知道 B 的存在。[依赖计数与就绪队列](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/runtime/tensormap_and_ringbuffer/runtime/scheduler/scheduler.h#L1164-L1195)
2. **填描述，再通知。** AI CPU 选中 AIV0，在这个核的 GM 描述槽中写入 C 的 `function_bin_addr`、参数和 block 信息，再向该核的 `DATA_MAIN_BASE` 寄存器写入本次派发编号。派发编号的最低位选择两个描述槽中的一个。[描述内容和槽位选择](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/runtime/tensormap_and_ringbuffer/runtime/scheduler/scheduler_dispatch.cpp#L124-L190) · [写入派发编号](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/runtime/tensormap_and_ringbuffer/runtime/scheduler/scheduler_context.h#L316-L327)
3. **取描述并调用。** 轮询者是 AIV0 自己：它的 Scalar 正在执行“读寄存器、比较、分支”的代码。检测到新编号后，执行器选槽、使旧缓存失效、向 `COND` 写接收确认 `ACK`，再用描述里的函数指针调用 C。编号告诉核去哪个槽取工作，函数指针才给出调用目标。[取描述槽](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/runtime/tensormap_and_ringbuffer/aicore/aicore_executor.cpp#L130-L175) · [按地址调用函数](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/runtime/tensormap_and_ringbuffer/aicore/aicore_executor.cpp#L29-L44)
4. **返回并报完工。** C 返回到执行器，执行器向 `COND` 写完成标记 `FIN`，然后继续轮询。只有收到退出信号，外层 kernel 才结束。进入 C 之后，函数里的向量和搬运指令依旧由核内前端派给对应流水线。[完成回报](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/runtime/tensormap_and_ringbuffer/aicore/aicore_executor.cpp#L238-L255) · [此前的 AIV 核内派发笔记](./昇腾910B1的AIV核内取指、派发与流水线同步.md)

从 AIV0 自己的 PC 看，这一轮走的是：

```text
执行器入口 → 轮询 → 调用 A → 返回执行器、报告完成
                 → 轮询 → 调用 C → 返回执行器、报告完成
                 → 轮询 → 收到退出信号 → 结束本次外层启动
```

若启用提前派发（early dispatch），一个核可以先收到子任务描述，再等前驱完成后的放行信号。它与普通路径的差别在于：等待期间，核是否已经知道下一份工作是什么。两种情况都是已经启动的执行器在等。[提前派发的等待条件](https://github.com/hw-native-sys/simpler/blob/31f9e72ee6832cd198b77df18c1c305e7fd83676/src/a2a3/runtime/tensormap_and_ringbuffer/aicore/aicore_executor.cpp#L176-L226)

回看最初的 SQ 问题，我现在会先问“这次通知发给谁”。Host 写 SQ doorbell，是通知设备调度系统消费外层启动任务。AI CPU 写每核派发编号，是通知正在轮询的执行器去取 GM 描述。到了子函数内部，`MTE2→V` 的 flag 又只约束特定流水线的数据依赖。这样就能把 **STARS 派发执行器、AI CPU 派发图节点、AI Core 前端派发机器指令** 三件事分别对到证据上。
