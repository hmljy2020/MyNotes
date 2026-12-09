# 昇腾 910B1 的 Ctrl CPU 运行什么，怎样确认它的型号？

日期：2026-12-09

## 遇到的问题

我在追一次 ReLU 从 Host 下发到昇腾 910B1 的过程。已经能在仿真里对上向量核从算子入口取指的时刻，但把时间往前拨到 Host 调用 launch 之前，还有个问题：此时卡上是谁在运行？安装包里同时有驱动和固件，设备日志里又出现了 Ctrl CPU。我想知道它运行什么软件、占用哪颗核，以及能否查出它的指令集、是否乱序执行和缓存层级。[一次 ReLU 的下发与执行](从一次ReLU理解昇腾910B1如何下发kernel.md)

## 先分清整张卡启动和一次 kernel 启动

整张卡启动时，设备处理器先执行启动固件，完成早期初始化，再进入设备操作系统。910B 的设备镜像里有 AArch64 Linux 内核和设备侧驱动。Host 上也有自己的 Linux 和 NPU 驱动，应用调用的 CANN Runtime 通常以用户态库的形式运行在应用进程里。安装包把几类软件一起交付，判断某段代码在哪里运行，需要看它由哪一侧装载和执行。

等到 Host 提交一次 ReLU，设备 Linux 已经可以调度服务进程。Runtime 为这次任务准备入口、参数和 stream，调度到向量核（AIV）后，AIV 才开始执行 ReLU 指令。设备日志显示，Ctrl CPU 可以处理驱动队列消息。要确定这一次普通 AI Core launch 是否经它转手，还需要能关联到同一任务的记录。

## 用位图找到运行控制任务的核

我先用 `npu-smi info -m` 核对产品型号，再从 Host 向 8 个 910B1 设备查询 HAL（硬件抽象层）与 DCMI（设备管理接口）。把管理接口的返回值和设备日志放在一起，就能把角色对应到设备 Linux 的逻辑 CPU 编号。这里的编号只描述这批设备的配置。

| 我想确认什么 | 读到的值 | 我的理解 |
| --- | --- | --- |
| Ctrl CPU 有几颗，分到哪里？ | HAL 返回核数 `1`、占用位图 `0x1`，8 个设备一致 | 位图只有第 0 位为 1，控制角色分给设备 `CPU0`。 |
| 其余 CPU 分配给谁？ | 设备日志给出 DCPU 起始编号 `1`、数量 `1`，AI CPU 位图 `0xfc`、数量 `6` | `CPU1` 分给 DCPU，`CPU2–7` 分给 AI CPU。这里的 AI CPU 和执行向量算子的 AIV 是两种执行资源。 |
| 控制核实际运行什么？ | 设备日志记录 `ccpu_os_sched[1]`，通信服务 HCCP 将亲和性设到 `cpuId:0`，驱动在 CCPU 上启用队列消息处理成功 | 至少有设备服务由 Linux 调度到这颗核上。 |
| 控制核的频率是多少？ | 通过 `dcmi_get_device_frequency` 选择 `DCMI_FREQ_CTRLCPU`，8 个设备均返回 `2000 MHz` | **2.0 GHz** 是本次管理接口的读数，单次查询无法给出不同负载下的频率变化。 |

## 为什么查型号会得到两个答案？

**第一条线索是 Host 查到的 `0x41d05`。** 我查询 `halGetDeviceInfo` 的 `MODULE_TYPE_CCPU / INFO_TYPE_ID`，8 个设备返回相同结果。公开驱动代码把这个值命名为 Cortex-A55。继续核对安装包中的设备模块 `drv_platform.ko`，可以看到 `devdrv_device_probe` 在初始化时用立即数拼出这个值，写进 `ctrl_cpu_id` 对应的位置。这样就解释了为什么 8 次查询都一致。Arm 的确把 A55 描述为顺序执行核，但要把这一性质归到这颗物理 CCPU 上，还缺少硬件身份的证据。[HAL 如何返回 CCPU ID](https://github.com/hicann/driver/blob/404f4e594c4c8cbdffa991736dcc9ad04e03736b/src/ascend_hal/dms/drv_devmng/ascend910/devdrv_manager_ai_core.c) · [驱动中的 CPU 型号编码](https://github.com/hicann/driver/blob/404f4e594c4c8cbdffa991736dcc9ad04e03736b/src/sdk_driver/inc/trs/devdrv_common.h) · [Arm Cortex-A55 规格](https://support.arm.com/compute-ip/cortex-a55)

**第二条线索来自启动固件。** 在本次检查的 `ascend_910b_device_boot.img` 中，文件偏移 `0x1c3fd0` 处有一条 `mrs x2, midr_el1`。这个 Arm 寄存器给出执行该指令的核的厂商和部件号。固件随后按这两个字段查表，表位于文件偏移 `0x1c5088`，唯一的表项是 `0x481fd022`，对应海思 `0x48`、部件 `0xd02`。Linux 将这组编号命名为 `HIP09`，util-linux 的 `lscpu` 型号表称其为 `TaiShan-v120`。这比通用设备库中出现的 `TaiShanV110` 字符串更有针对性。通用库同时列出了多款 CPU，而 V110 的部件号是 `0xd01`。[Linux Arm64 CPU 编码](https://github.com/torvalds/linux/blob/v6.16/arch/arm64/include/asm/cputype.h) · [lscpu 的海思型号表](https://github.com/util-linux/util-linux/blob/v2.41.2/sys-utils/lscpu-arm.c)

这两条线索分别回答了“驱动会报什么型号”和“这段启动代码会识别什么核”。现有证据支持设备运行 **AArch64**，并让海思 `0x48 / 0xd02` 成为值得核实的候选。要把型号落实到运行控制任务的 `CPU0`，还需要这颗核在设备 Linux 下的 MIDR 读数。

## 缓存和乱序执行，能确认到哪里？

Hi1980B ASIC 设备树把 8 个逻辑 CPU 列为两组，每组 4 个，并有一个标记为第三级的缓存节点。树中没有给出这个缓存的容量，也没有从 `CPU0` 连到该节点的 `next-level-cache` 属性。因此，目前能记录的是平台描述里有 L3。`CPU0` 的 L1、L2、L3 各有多大、分别和谁共享，以及这颗核是否乱序执行，都还没有确认。

最直接的复核位置是**设备侧 Linux**。下面两步分别读取 `CPU0` 的型号寄存器，以及 Linux 为它枚举出的每一级缓存的级别、类型、容量和共享核列表。这些命令还没有在设备 Linux 中执行过。在 Host 上执行会得到宿主处理器的数据。

```sh
cat /sys/devices/system/cpu/cpu0/regs/identification/midr_el1

for cache in /sys/devices/system/cpu/cpu0/cache/index*; do
    paste -d ' ' "$cache/level" "$cache/type" "$cache/size" "$cache/shared_cpu_list"
done
```

回到 kernel 下发这条线，我用设备 Linux 的调度和亲和性记录判断谁在运行控制服务，用 AIV 的任务和指令记录判断谁在执行 ReLU。如果继续追 barrier 在等谁，我需要查 AI Core 内部的流水和同步事件。确定 CCPU 型号解决的是控制服务运行在哪种核上的问题。
