# 昇腾 910B1 的 stream、SQ 与 17 种 SQE 任务类型

日期：2026-12-09

## 遇到的问题

我在追一个 ReLU 算子怎样从 Host 下发到 910B1。调用 `rtKernelLaunch` 时，我传进去的是一条 stream，到了驱动里看到的却是 SQ、SQE 和 doorbell。我想把这几层接起来：整张卡上的任务是不是都排进同一条队列？如果我在同一条 stream 上先后启动 ReLU 和 Add，队列里实际放了什么，设备又怎么知道该执行哪个算子？[前一篇关于 ReLU 下发的笔记](从一次ReLU理解昇腾910B1如何下发kernel.md)

## 一条 stream 的任务怎样进入 SQ

对这次普通 kernel launch，我把它理解成**每条 stream 对应一条提交队列 SQ，SQ 的每个槽位可以放一条任务描述 SQE**。stream 是 Host 程序表达任务先后顺序的方式。SQ（Submission Queue）是 Runtime 向设备提交任务的队列。Runtime 在分配队列时记录 `streamIdToSqIdMap_[streamId] = sqId`，所以我看 trace 时会区分流编号和队列编号。一张设备可以有多条 SQ，各有自己的队头和队尾。[Runtime 的 stream 到 SQ 映射](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/stream/stream_sqcq_manage.cc#L395-L417)

SQE（Submission Queue Entry）回答的是“这次要设备做什么”。如果在同一条 stream 上连续启动两个普通 kernel，SQ 里依次放入 ReLU 和 Add 的启动描述；两段指令代码都在各自入口指向的位置。流里也可以排不同种类的任务，例如先异步拷入输入，再运行 kernel，最后异步拷回输出。[同一条 stream 上的拷贝与计算示例](https://www.hiascend.com/doc_center/source/en/CANNCommunityEdition/900/programug/acldevg/runtime_doc_dev_0013.html)

写好 SQE 后还要发布队尾。假设队列原先为空，`head = tail = 5`。Host 把任务描述写进 `SQ[5]`，在公开驱动的一条硬件队列路径里，随后执行写屏障，向 doorbell 写入新队尾 `6`。这样设备就知道槽位 5 已经可供消费。等 block 实际派到核上，核才开始取指。[填充 SQE 和更新队尾](https://github.com/hicann/driver/blob/404f4e594c4c8cbdffa991736dcc9ad04e03736b/src/ascend_hal/trs/core/trs_sqcq.c#L1500-L1568) · [doorbell 写入](https://github.com/hicann/driver/blob/404f4e594c4c8cbdffa991736dcc9ad04e03736b/src/ascend_hal/trs/core/trs_sqcq.c#L567-L571)

## STARS 的 17 种顶层任务类型

我按 CANN Runtime 的 `v100` 枚举 `rtStarsSqeType` 统计 SQE 头部的类型编码。下面共 **17 种**，包含占位项 `PLACE_HOLDER`。另有四个特殊编码不计入：保留值 `RESV`、枚举边界 `END`、无效值 `INVALID` 和 DVPP 虚拟类型 `VIR_TYPE`。各行是为了阅读按用途归组；这份源码列出的是类型编码，具体硬件的支持范围要按型号核实。[STARS SQE 类型枚举](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/inc/sqe/v100/stars_sqe.hpp#L25-L47)

| 用途 | SQE 类型及编码（十进制） | 数量 |
| --- | --- | ---: |
| 计算任务 | `FFTS`（0）、`AICPU`（1） | 2 |
| 事件与通知 | `EVENT_RECORD`（4）、`EVENT_WAIT`（5）、`NOTIFY_RECORD`（6）、`NOTIFY_WAIT`（7） | 4 |
| 写值、搬运与通信 | `WRITE_VALUE`（8）、`SDMA`（11）、`ROCCE`（16）、`PCIE_DMA`（17） | 4 |
| 图像与视频处理 | `VPC`（12）、`JPEGE`（13）、`JPEGD`（14） | 3 |
| 其他专用任务 | `DSA`（15）、`CDQM`（19） | 2 |
| 占位与条件控制 | `PLACE_HOLDER`（3）、`COND`（20） | 2 |

## ReLU 对应表中的哪一项

对于前面这个纯向量 kernel，公开 Runtime 中的普通 AIV 提交路径构造一条 64 字节 SQE。我读这条描述时主要看四项。[SQE 布局](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/inc/sqe/v100/stars_kernel.hpp#L164-L191) · [向量任务的子类型](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/task/task_info/davinci/davinci_kernel_task_v100.cc#L611-L629) · [Runtime 填写任务头、入口和参数地址](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/task/task_info/davinci/davinci_kernel_task_v100.cc#L905-L982)

| 要回答的问题 | 在 ReLU 中怎样读 |
| --- | --- |
| STARS 怎样解析这条 SQE？ | 顶层 `header.type = FFTS`（编码 0）。 |
| 用哪类核、启动多少个 block？ | `fftsType = AIV_ONLY`，本次 `block_dim = 1`。 |
| 核执行 ReLU 还是 Add？ | 入口 PC 指向具体 kernel 的代码。两个纯向量算子可以共用前两层类型，各自的入口决定实际执行哪段指令。 |
| 核到哪里找输入和输出？ | SQE 给出参数区地址。核从 `PARA_BASE` 指向的参数区读出 `input` 和 `output` 两个 GM 指针，再按指针访问张量。 |

这里有两份证据。字段名和编码来自 Runtime 源码；ReLU 的 910B1 模型记录则显示 `stream 2 / task 0` 的 `block 0` 在 AIV 核上执行并读出了两个参数。那次实验没有抓取真卡 SQ 里的原始 64 字节。
