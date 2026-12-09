# 昇腾 910B1 的算子 kernel 如何从 Host 下发到 Device 执行

日期：2026-12-09

## 遇到的问题

我想弄清楚，Host 程序调用一行 `rtKernelLaunch` 之后，昇腾 910B1 上的核是怎么开始执行算子的。最初我的理解是“把一段指令放到设备内存”。顺着这个想法往下问，就有几个地方接不上了：哪段程序负责放进去？代码放好以后，卡怎么知道什么时候开始、从哪里取指、这次要处理哪块数据？

我用一个小到可以把每一步对上号的 ReLU 来理解这个过程。它只启动一个向量计算块，输入是 64 个 FP32 数，输出是逐元素的 `max(x, 0)`。这样，Host 上的一次拷贝、一次 launch，以及核内的一次读和一次写，都有明确的对象。

## 顺着问题理解下发过程

### 1. 下发 kernel，就是把指令放到设备内存吗？

这个想法解释了**装载**。实验里，离线编译和链接先生成面向 `dav-c220-vec` 向量核的 `relu_probe.elf`。随后 Host 把这个文件读入自己的内存，调用 `rtDevBinaryRegister` 注册设备程序，再用 `rtFunctionRegister` 建立 Host 侧标识和设备函数之间的关联。等到要执行时，runtime 需要保证程序已经驻留在目标设备上，才能算出设备入口 PC，即“程序在设备上的装载基址 + 函数在程序内的偏移”。CANN 支持延迟装载，所以“Host 已经注册 ELF”和“代码已经进了卡上内存”可以发生在不同时间。[CANN 程序装载源码](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/kernel/program.cc#L730-L766) · [设备入口 PC 的计算](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/kernel/kernel.cc#L103-L117)

装载解决了“从哪里取指”。要让其中一个函数开始工作，Host 还要提交**一次具体的执行任务**。同一份代码驻留期间，可以有多次独立的任务提交。

### 2. 调用 launch 的时候，Host 又传了什么？

这个例子里，Host 用 `rtMalloc` 在卡上 HBM（高带宽内存）中分配输入、输出两块缓冲区。下面是实验中与下发直接相关的几行，省略了返回值检查和输出缓冲区初始化。

```cpp
// args[0] 和 args[1] 已经分别保存输入、输出缓冲区的设备地址。
rtMemcpy(args[0], sizeof(input), input.data(), sizeof(input), RT_MEMCPY_HOST_TO_DEVICE);
rtKernelLaunch(name, 1, args, sizeof(args), nullptr, stream);
rtStreamSynchronize(stream);
rtMemcpy(output.data(), sizeof(output), args[1], sizeof(output), RT_MEMCPY_DEVICE_TO_HOST);
```

第一行传的是**输入数据**，64 个 FP32 数共 256 字节。第二行提交的是**计算任务**。`name` 是这个例子注册过的函数标识，`1` 表示启动一个 block，`stream` 指定任务提交到哪条执行流。真正传给 ReLU 函数的实参在 `args` 里：两个 64 位设备地址，合计 **16 字节**。这两个值会出现在设备可读的参数区，AIV 启动后从那里取出它们。因此，“传数据”和“传指向数据的地址”在这段 Host 代码里可以精确地分开。第三行让 Host 等待该 stream 上已提交的工作完成，随后第四行才把输出读回来。

### 3. 一直说的 runtime 到底是什么？它和我的程序是两个进程吗？

这里的 runtime 是 **Host 上的 CANN 运行时库**。我的程序调用 `rtKernelLaunch` 时，是当前 CPU 线程从应用代码进入动态库函数；两者属于同一进程，共享虚拟地址空间。这时 CPU 正在执行准备任务的软件代码，稍后执行 ReLU 机器指令的则是卡上的向量核（AIV）。本例仿真程序链接的是 `libruntime_camodel.so`，真卡使用 Host 侧的 CANN runtime。

在公开的 STARS 下发源码里，可以看到运行时取得 kernel 的设备入口、为 stream 分配任务、准备参数，把入口和 block 数等信息关联到任务上，最后调用设备对象的 `SubmitTask`。这样我才理解，Host 上那一行看似普通的函数调用，怎样一步步变成调度器可以接收的工作。[STARS 下发实现](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/launch/aix_stars.cc#L795-L883) · [任务提交](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/launch/aix_stars.cc#L532-L556)

### 4. Runtime 还没提交任务时，Device 在做什么？

我把时间停在 `rtKernelLaunch` 的前一行，就能看清这一点。Host 可以已经在向卡上拷贝数据，设备代码也可能已经就位，但调度器还没有收到**这一次 ReLU** 的执行任务。整张卡此时可以处理传输、执行其他已提交的任务，也可能有计算核空闲。提交之后，还要等任务被调度到 AIV，核才会从指定入口取指。Host 从 launch 调用返回、设备开始执行、设备执行完毕，是三个不同的时刻。

后来我在 910B1 真卡的设备日志里看到了另一个同时运行的角色。设备 Linux 把通信服务绑定到逻辑 `CPU0`，还启用了由 Ctrl CPU 处理驱动队列消息的功能。这样就能分别回答「谁在运行设备服务」和「谁从 ReLU 入口取指」。前者有设备日志为证，后者有 AIV 仿真记录为证。这次普通 launch 是否经过 Ctrl CPU 仍待核实。[910B1 的 Ctrl CPU 运行什么，怎样确认它的型号](昇腾910B1的Ctrl-CPU运行什么与如何确认核型号.md)

### 5. Runtime 往下调谁？驱动跑在哪里？CPU 怎么通知卡？

顺着函数调用再往下，Host 上还有两层驱动软件。用户态的 `libascend_hal.so` 给 runtime 提供队列和内存拷贝接口。本机 Linux 显示，绑定加速卡 PCI 端点的驱动名为 `devdrv_device_driver`，提供它的内核模块叫 `drv_pcie_host`。用户态库和 Linux 内核模块都由 Host CPU 执行。我原先还问过，驱动能不能理解为“设备的操作系统”。看执行位置就清楚了：这里的驱动属于 Host 侧软件，负责让 Host 访问卡；设备侧操作系统或固件运行在设备自己的处理器上。[昇腾驱动源码](https://gitcode.com/cann/driver)

**对于 launch**，驱动提供提交队列（SQ）接口。一种提交方式是先通过 `halSqMemGet` 取得可写槽位，写好任务描述符，再通过 `halSqMsgSend` 发布新增命令；另有 `halSqTaskSend` 提交接口。STARS 的通用队列项为 64 字节，头部有任务类型、block 数、stream ID 和 task ID。这里的关键是先把条目写完整，再让设备知道哪些条目可用。典型 PCIe 设备可以通过写一个映射到 CPU 地址空间的寄存器（doorbell）通知硬件。这解释了为什么 CPU 用访存指令就能发出通知，具体写入的含义由设备接口规定。[队列接口定义](https://gitcode.com/cann/driver/blob/master/pkg_inc/hal_pkg/trs_pkg.h) · [Linux 设备 I/O 文档](https://docs.kernel.org/driver-api/device-io.html)

**对于同步的 Host → Device 拷贝**，在本机 runtime 引用的驱动符号中能找到 `drvMemcpy`。走 DMA（直接内存访问）路径时，驱动安排源地址、目的地址和长度，并准备设备可访问的内存映射，DMA 引擎负责搬运。于是“谁发起 API 调用”和“谁传输这批字节”也有了各自的答案。[昇腾驱动内存拷贝说明](https://gitcode.com/cann/driver/blob/master/src/ascend_hal/svm/README.md) · [Linux DMA 地址映射指南](https://docs.kernel.org/core-api/dma-api-howto.html)

### 6. PCIe 在哪一段起作用？它怎么和核内搬运接上？

PCIe 是设备互联标准。在这台鲲鹏主机上，Linux 报告所查昇腾加速卡端点的链路速率为 16.0 GT/s、宽度为 ×16，对应 **PCIe 4.0 ×16**。Host 可以通过这条链路访问设备映射的寄存器，设备也可以通过它发起对 Host 内存的 DMA 读请求。所以即使数据从 Host 流向 Device，读请求仍然可以由卡发起。[Linux PCI 设备的地址映射](https://docs.kernel.org/core-api/dma-api-howto.html#cpu-and-dma-addresses)

对于这份 ReLU 输入，我现在会画出两段路径。**Host 内存 → PCIe → 卡上 HBM** 由 kernel 启动前的 H2D 拷贝完成。**卡上 HBM → 核内 UB（片上缓冲区）** 则发生在 AIV 开始执行之后，由 kernel 中的 MTE2 搬入指令完成。向量流水在 UB 上执行 `VRELU`，随后 MTE3 把结果写回 HBM。只有在 Host 要取回结果时，才再走一次 Device → Host 传输。[昇腾核内流水与同步说明](https://www.hiascend.com/doc_center/source/zh/canncommercial/80RC3/apiref/ascendcopapi/atlasascendc_api_07_0256.html)

## 一次 launch 在设备上留下了什么证据

在 CANN 9.2.0-beta.1 的 910B1 仿真器上，这次 ReLU 的 64 个输出全部正确。我把同一次运行的调度记录和指令记录放在一起，逐项对应 Host 交给设备的信息。

| Host 发起的操作 | 同一次仿真中能对上的记录 |
| --- | --- |
| 在指定 stream 启动一个 block | 调度记录给出 stream 2、task 0、类型 AIV、`block_dim = 1`，block 0 被分配到 core 0。 |
| 传入输入、输出两个设备地址 | AIV 从 kernel 入口取指，标量指令读 `PARA_BASE` 取得参数区基址，再从那里加载两个地址。MTE2 搬入使用第一个地址，MTE3 写回使用第二个。 |
| 对搬入 UB 的这份输入执行 ReLU | 在这次模型记录里，前端在 tick 1008 把 `VRELU` 放入向量队列，MTE2 在 tick 1390 发出搬入完成事件，`VRELU` 到 tick 1392 才出队。提交 kernel、核内派发指令、等待数据就绪，分别有自己的观测点。 |

回到最初的问题，我现在可以沿一次调用把它讲完整：**Host 注册设备程序并准备输入 → runtime 确保目标设备上的入口可用，准备本次参数和任务 → 通过驱动发布任务 → 设备调度到 AIV → AIV 从入口取指、读取参数、搬运并计算 → Host 等待完成并取回结果。** 本机硬件上核对过的是 PCIe 链路和驱动绑定；上表的任务和指令时序来自仿真。真卡上的一次 launch 具体采用哪条队列提交路径、这笔 256 字节传输由哪种拷贝机制完成，仍有待真卡记录确认。
