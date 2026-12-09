# 从一次 ReLU 理解昇腾 910B1 如何下发 kernel

日期：2026-12-09

## 遇到的问题

我想从 Host 上的一行 `rtKernelLaunch` 出发，弄清 910B1 怎么开始执行第一条指令。起初我把“下发 kernel”理解成把机器码拷到卡上。但如果代码在第一次执行后还留在卡上，第二次换一块输入再调用时，Host 究竟还要发送什么？为了回答这个问题，我跟了一次单 block 的 ReLU，从 Host 的两次 API 调用，一直看到向量核读取参数、搬入数据和执行 `VRELU`。

## 学到的解决方法与知识

### 从第二次调用看懂第一次装载

我现在把三个动作分开看。**装载代码**让设备能够取指。CANN 可以在首次使用时装载设备程序，按设备上的程序基址和函数偏移算出入口 PC。只要同一份程序还驻留在这张卡上，后续调用就能复用这个入口。**传输入数据**让这次要处理的值到达设备内存。**提交执行任务**才告诉调度器，这次要用哪个入口、哪些参数、启动几个 block。代码已经就位时，设备仍然可以在处理别的任务。[CANN 程序装载与复用](https://github.com/hicann/runtime/blob/master/src/runtime/core/src/kernel/program.cc#L690-L725) · [设备入口地址的计算](https://github.com/hicann/runtime/blob/master/src/runtime/core/src/kernel/kernel.cc#L101-L115)

这次 ReLU 的两个大小帮我分清了“数据”和“参数”。输入是 64 个 FP32 值，共 **256 字节**，先由 `rtMemcpy` 从 Host 内存传到卡上 HBM。kernel 的实参是输入和输出的两个设备地址，共 **16 字节**。Host 调用 `rtKernelLaunch(name, 1, args, sizeof(args), nullptr, stream)` 时，`args` 里装的是这两个地址，`1` 是本次启动的 block 数。换一批数据时，入口 PC 可以保持相同，实参可以指向另一对缓冲区。

### 谁在 CPU 上运行，谁在卡上执行

| 我追到的组件 | 它在这次调用里做什么 |
| --- | --- |
| Host 程序与 CANN runtime | 两者在同一个进程中。调用 `rtKernelLaunch` 时，当前 CPU 线程进入 runtime 库函数，准备任务并向指定 stream 提交。 |
| Host 驱动 | 用户态驱动库 `libascend_hal.so` 提供拷贝和队列接口。本机 Linux 把加速卡绑定到名为 `devdrv_device_driver` 的 PCI 驱动，提供它的内核模块叫 `drv_pcie_host`。这些软件都在 Host CPU 上执行。 |
| 设备调度器和向量核 AIV | 调度器将就绪任务分派给核。AIV 从 kernel 入口取指，再根据这次调用的实参访问数据。 |

“下发”在驱动接口里有更具体的含义。驱动提供 `halSqMemGet` 取得提交队列的可写槽位，另有 `halSqMsgSend` 发布新增命令。把描述符写完整、让设备知道哪些槽位已经就绪，是两个动作。在采用 doorbell 的设备上，CPU 可以通过内存映射 I/O 写设备寄存器来通知硬件，普通访存指令就足以表达这次通知。[STARS 任务提交源码](https://github.com/hicann/runtime/blob/master/src/runtime/core/src/launch/aix_stars.cc) · [昇腾队列接口定义](https://gitcode.com/cann/driver/blob/master/pkg_inc/hal_pkg/trs_pkg.h) · [Linux 设备 I/O 文档](https://docs.kernel.org/driver-api/device-io.html)

### 同一份输入经过两次搬运

第一次是 **Host 内存 → PCIe → 卡上 HBM**。本机 Linux 报告所查加速卡端点的链路为 PCIe 4.0 ×16。走 DMA 路径时，驱动安排地址和长度，DMA 引擎发起搬运。即使数据方向是 Host 到 Device，读请求也可以由卡发起。第二次是 **卡上 HBM → 片上 UB**。这发生在 kernel 启动之后，由核内 MTE2 搬入；随后 VEC 计算，MTE3 把结果从 UB 写回 HBM。[Linux DMA 地址映射指南](https://docs.kernel.org/core-api/dma-api-howto.html) · [昇腾核内流水说明](https://www.hiascend.com/doc_center/source/zh/canncommercial/80RC3/apiref/ascendcopapi/atlasascendc_api_07_0256.html)

### 仿真核对到了哪一步

在 CANN 9.2.0-beta.1 的 910B1 仿真器上，这个 ReLU 的 64 个输出全部正确。指令日志里，AIV 先读特殊寄存器 `PARA_BASE`，再从参数区取出两个地址。之后 MTE2 用第一个地址读输入，MTE3 用第二个地址写结果。我也对照了同一条 `VRELU` 的两份日志：一次运行中，前端在 tick 1008 把它放入向量队列，等到 MTE2 的事件满足后，tick 1392 才看到它出队。入口 PC、参数地址和指令出队时刻，分别回答了“从哪里取指”“处理哪块数据”和“这条计算指令何时能继续”。

这次从 Linux 直接核对到的是 PCIe 链路和驱动绑定，从仿真观察到的是 AIV 的指令与参数读取。真卡上这次 launch 实际采用哪条队列提交路径、这笔 256 字节拷贝由哪种机制完成，仍需要真卡运行记录来确认。
