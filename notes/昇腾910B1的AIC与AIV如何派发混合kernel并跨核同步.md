# 昇腾 910B1 的 AIC 与 AIV 如何派发混合 kernel 并跨核同步

日期：2026-12-09

## 遇到的问题

在前一篇笔记里，我跟到了 Host 把 kernel 的任务描述写入提交队列（SQ）、通过 doorbell 发布新队尾这一步。接下来我想弄清楚：设备看到这条描述后，谁开始取指？尤其是矩阵乘后接激活的混合算子，Host 只调用一次 launch，AIC 和 AIV 怎么知道各自该跑哪段代码？如果它们能独立往前跑，AIV 又怎么知道矩阵结果已经写好了？[前一篇：stream、SQ 与 SQE](昇腾910B1的stream、SQ与17种SQE任务类型.md)

## AIC 和 AIV 各自能执行一段完整的程序

910B1 采用分离架构。AIC 是矩阵核，AIV 是向量核，各有自己的 Scalar 单元，能够独立取指、译码并推进自己的程序计数器（PC）。我所理解的“完整的核”指的是这种独立执行能力。Vector 是 AIV 内部的向量计算单元；同一个 AIV 还要执行标量指令和搬运指令。[Atlas A2 分离架构说明](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/82RC1alpha002/opdevg/Ascendcopdevg/atlas_ascendc_10_0072.html)

之前的单核 ReLU 仿真让我看清了这个层次。AIV 从入口取到的第一条是标量指令。随后它从 `PARA_BASE` 读取参数区地址，取出输入、输出两个指针，把搬入指令派给 MTE2，把 `VRELU` 派给 Vector，再把写回指令派给 MTE3。Host 的一次 launch 就能让一个 AIV 完成这一整段工作。[ReLU 的模型执行记录](从一次ReLU理解昇腾910B1如何下发kernel.md)

## SQ 提交一次 kernel，设备把 block 派到核

SQE（提交队列项）描述一次任务。对于普通的纯 AIV kernel，STARS 调度路径从描述中取得核类型、`blockDim`、入口 PC 和参数地址。假设 `blockDim = 8`，一次 launch 就有 8 个 block 实例需要调度。每个实例执行同一份代码，可以用自己的 block 编号选择数据分片。核类型决定哪些核可以执行，`blockDim` 给出工作规模；具体落到哪个物理核，要看实际调度结果。[Runtime 构造计算任务 SQE](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/task/task_info/davinci/davinci_kernel_task_v100.cc#L905-L982)

我现在用两个观测点区分提交与启动。Host 写 SQ doorbell 时，新任务对设备可见；在 ReLU 模型中，`block 0` 已经分给 AIV 核，且取指单元向入口 PC 发起请求时，才观察到这个实例开始执行。现有记录未展示设备内部触发首次取指的具体握手。

## 混合 kernel 有两个入口，公共代码按实例执行

以“一个 AIC 做矩阵乘、同组两个 AIV 做激活”为例。在手写的 Ascend C 混合 kernel 中，可以用 `if ASCEND_IS_AIC` 和 `if ASCEND_IS_AIV` 标出各自负责的源码；高阶库也可以在内部完成这种区分。编译时，核类型已经确定，各自生成对应的代码段。Host 提交一条 SQE，它指向设备内存中的 FFTS+ 混合任务描述，其中分别填入 AIC 入口 PC、AIV 入口 PC 和核配比。[源码中的条件编译](https://asc.gitcode.com/guide/programming_guide/language_extension/simd_builtin_keywords.html) · [SQE 引用混合任务描述](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/task/task_info/davinci/davinci_kernel_task_v100.cc#L365-L382) · [两个入口和配比的填写](https://github.com/hicann/runtime/blob/8cca80933fb717e421d3ccedafd52b1aa0ab5db3/src/runtime/core/src/task/task_info/davinci/davinci_kernel_task_v100.cc#L735-L753)

如果核类型为 `MIX_AIC_1_2`、`blockDim = 1`，AIC 从矩阵代码的入口取指，两个 AIV 分别从同一个向量代码入口取指，各自维护 PC。这也修正了我对“公共代码两边各执行一次”的理解：如果一段公共索引计算在两份编译结果中都保留，而且三个实例都走到它，那么这段逻辑一共执行三次。公共代码如果会写同一个 GM 地址，就得在代码里明确由哪个实例写。[Ascend C 的混合核配比](https://www.hiascend.com/doc_center/source/zh/CANNCommunityEdition/82RC1alpha001/API/ascendcopapi/atlasascendc_api_07_0218.html)

## 跨核同步用同一个编号，每个接收核各自计数

矩阵乘和激活之间真正要保证的顺序是 **AIC 写完 GM，AIV 才去读这块结果**。下面是一次单向交接的示意，假设 3 号跨核事件可用，省略分片和搬运代码。

```cpp
constexpr uint16_t resultReady = 3;

if ASCEND_IS_AIC {
    // 做矩阵乘，用 Fixpipe 将结果从 L0C 写回 GM。
    AscendC::CrossCoreSetFlag<2, PIPE_FIX>(resultReady);
}

if ASCEND_IS_AIV {
    AscendC::CrossCoreWaitFlag<2>(resultReady);
    // 把本实例负责的数据从 GM 搬到 UB，然后做激活。
}
```

我起初把 flag 想成三颗核共同加减的一个寄存器。沿着这段代码走一遍，区别就清楚了。模式 2 在同组 AIC 和 AIV 之间传递通知。`PIPE_FIX` 使通知等到前面的结果写回完成。AIC 发出一次 3 号通知，两个 AIV 的 3 号计数**各加 1**。AIV0 的 Wait 只消费自己的计数，AIV1 晚些到达仍能通过。若某个 AIV 先到，计数为 0，它的后续指令就要等。若 AIC 还需要确认缓冲区可以复用，可以用另一个编号做反向交接：两个 AIV 都发出通知后，AIC 的对应计数才增加 1。[跨核事件的计数和模式 2 规则](https://asc.gitcode.com/api/SIMD-API/basic_api/sync_control/inter_core_sync/CrossCoreSetFlag_ISASI.html)

每个 AIC、每个 AIV 在这种模式下各有 16 个逻辑 flag 编号（0–15），选用时要避开算子所用库已经占用的编号。这个数描述的是程序可见的同步状态，计数器在芯片里的物理位置仍未确认。单 AIV ReLU 的取指和核内流水有仿真记录；这里的混合派发和跨核交接来自 Runtime 源码与架构文档，尚未用这组混合 kernel 做逐指令验证。[2201 架构的核间同步说明](https://asc.gitcode.com/guide/programming_guide/advanced_programming/hardware_implementation/architecture_spec/npu_arch_2201.html)
