# Linux 2.6.39.4 源码学习指南

**从一次阻塞的 `read()` 开始，学会用源码和运行记录解释性能问题。**

适用版本为本仓库 `2.6.39.4` 分支，基准提交 `ee06eceb`。实验使用 x86_64、GCC 11 和 QEMU。默认你能读基本的 C 代码，会用终端，但还没有系统读过内核。若目标是 Android 系统性能分析，优先学会区分线程在执行、等 CPU、等资源这三种情况。

> **第一天的核心问题**　 父进程等了大约 20 ms 才往管道写入一个字节，子进程的 `read()` 也等了约 20 ms。这段时间里，调度器到底让子进程排了多久的队？
>
> 本项目一次实测中，子进程从睡眠切出到再次切入共 **19.789 ms**。其中切出到唤醒事件占 **19.662 ms**，唤醒事件到切入只占 **0.127 ms**。先在[第 2 章](#pipe)读懂这三个时间点，再用[实验 A](#lab-a)测自己的数据。

<a id="toc"></a>

## 导航

| 想做什么 | 从哪里开始 |
|---|---|
| 今天就开始 | [1　第一小时与项目地图](#start) · [2　管道读写与调度时间线](#pipe) |
| 按周学习 | [3　八周学习计划](#plan) · [4　源码阅读方法](#method) |
| 明白系统和进程从哪里来 | [5　启动与 PID 1](#boot) · [6　系统调用与进程生命周期](#process) |
| 主攻 CPU 性能 | [7　调度器与 CFS](#sched) · [8　等待队列、锁、中断与定时器](#wait) |
| 主攻内存和 I/O | [9　地址空间、缺页与回收](#mm) · [10　VFS、页缓存与块层](#vfs) |
| 继续向外扩展 | [11　网络、驱动与 CPU 电源管理](#more) · [12　迁移到 Android 性能分析](#android) |
| 让代码跑起来 | [13　索引、构建与符号](#build) · [14　实验 A　调度事件](#lab-a) · [15　实验 B　写时复制](#lab-b) |
| 检验掌握程度 | [16　排错、结课任务与笔记模板](#check) · [17　项目内阅读材料](#refs) |

文内的源码链接相对于仓库根目录，行号对应上述提交。阅读器不支持 `#L` 行号时，用链接文字里的文件路径和行号跳转。所有命令默认在源码根目录的 Bash 中执行。`→` 表示下一处要追踪的代码，可能经过宏、函数指针或异步唤醒。跨任务、跨时间的部分会单独说明。

<a id="start"></a>

## 1　第一小时与项目地图

### 1.1　先用 60 分钟走完一条路径

| 时间 | 操作 | 完成标志 |
|---|---|---|
| 0～10 分钟 | 运行下方检查命令，打开 [`fs/pipe.c:90`](fs/pipe.c#L90) | 找到 `pipe_wait()` 中唯一一次 `schedule()` |
| 10～25 分钟 | 向上找 `pipe_read()`，向下读 [`kernel/sched.c:4074`](kernel/sched.c#L4074) | 能指出谁设置睡眠状态、谁把任务从运行队列移走 |
| 25～40 分钟 | 读 [`fs/pipe.c:626`](fs/pipe.c#L626) 和 [`kernel/sched.c:2456`](kernel/sched.c#L2456) | 能解释写入方如何找到读者，以及为什么唤醒后还要等 |
| 40～50 分钟 | 用第 2 章的 trace 手算两段延迟 | 写出两个相减公式，单位换算到微秒 |
| 50～60 分钟 | 有镜像就运行实验 A，没镜像就先完成第 13 章的独立构建 | 保存一条自己能解释的时间线，标记尚未证实的判断 |

```bash
git branch --show-current
git log -1 --oneline
head -n 5 Makefile
rg -n 'pipe_wait\(|wake_up_interruptible_sync_poll' fs/pipe.c
rg -n 'void __sched schedule\(|int try_to_wake_up\(|trace_sched_(switch|wakeup)\(' kernel/sched.c
```

没有 `rg` 时可用 `git grep -nE '表达式' -- 文件名` 搜索受版本控制的文件。对本地生成的 `.config`、`System.map` 等使用 `grep -nE`。

### 1.2　认清这份源码的边界

版本号见 [`Makefile:1`](Makefile#L1)。当前提交包含 GCC 11 兼容改动，例如 [`Makefile:361`](Makefile#L361) 中的 `-fno-pie` 和 [`include/linux/compiler-gcc11.h`](include/linux/compiler-gcc11.h)。本地工作区已有构建产物，重新克隆后需要单独生成。先区分三件事。

| 证据 | 能确认什么 | 不能据此确认什么 |
|---|---|---|
| `Kconfig`、`Makefile` 和源文件 | 有哪些实现，什么条件下参与编译 | 当前镜像选择了哪一个分支 |
| `.config`、`include/generated/autoconf.h`、`System.map` | 当前构建的配置与链接符号 | 函数在某一次运行中一定执行过 |
| 虚拟机串口输出、调度事件、`/proc` 计数 | 该次实验发生的事件和统计变化 | 真实手机上的性能数值或全部因果关系 |

本次工作区的配置如下。若换了分支或配置，先重查。

| 配置 | 阅读上的影响 |
|---|---|
| `CONFIG_X86_64=y`、`CONFIG_SMP=y`、`CONFIG_NR_CPUS=64` | 读 x86-64 的入口。64 是配置上限，实验只给虚拟机 1 个 vCPU |
| `CONFIG_PREEMPT_VOLUNTARY=y`、`CONFIG_HZ=1000`、`CONFIG_NO_HZ=y`、`CONFIG_HIGH_RES_TIMERS=y` | 区分调度请求、实际切换和定时器到期。不能从 HZ 推出线程固定每 1 ms 切换 |
| `CONFIG_FAIR_GROUP_SCHED=y`、`CONFIG_CGROUP_SCHED=y` | 同一个 `sched_entity` 类型既能代表任务，也能代表调度组 |
| `CONFIG_SLUB=y`、`CONFIG_TRANSPARENT_HUGEPAGE` 关闭 | 小对象跟 `mm/slub.c`。实验 B 采用 x86-64 的 4 KiB 基本页 |
| `CONFIG_EXT3_FS=y`、`CONFIG_EXT4_FS` 关闭 | 读普通文件时选 Ext3，内存中的管道无需 Ext3 |
| `CONFIG_SCHEDSTATS=y`、`CONFIG_DEBUG_FS=y`、`CONFIG_EVENT_TRACING=y` | 能读任务调度统计，实验 A 可开启指定的调度事件 |
| `CONFIG_SCHED_DEBUG`、`CONFIG_FUNCTION_TRACER`、`CONFIG_DEBUG_INFO` 均关闭 | 不预设有 `/proc/sched_debug`、函数跟踪器或源码级调试信息 |
| `CONFIG_CPU_FREQ_DEFAULT_GOV_USERSPACE=y`、`CONFIG_CPU_FREQ_GOV_ONDEMAND=y` | 默认选择 userspace，另编入 ondemand。虚拟 CPU 是否支持实际调频还取决于驱动 |

```bash
grep -E '^(# )?CONFIG_(X86_64|SMP|NR_CPUS|PREEMPT_VOLUNTARY|HZ|NO_HZ|HIGH_RES_TIMERS|FAIR_GROUP_SCHED|CGROUP_SCHED|SLUB|TRANSPARENT_HUGEPAGE|EXT[34]_FS|SCHEDSTATS|DEBUG_FS|EVENT_TRACING|SCHED_DEBUG|FUNCTION_TRACER|DEBUG_INFO|CPU_FREQ_DEFAULT_GOV_USERSPACE|CPU_FREQ_GOV_ONDEMAND)(=| )' .config
```

### 1.3　按问题找目录

| 目录 | 带着什么问题进入 | 第一处入口 |
|---|---|---|
| `init/` | 什么时候有了第一个用户进程 | [`init/main.c:456`](init/main.c#L456) |
| `arch/x86/` | CPU 怎样进入内核，怎样恢复另一个任务 | [`arch/x86/kernel/entry_64.S:455`](arch/x86/kernel/entry_64.S#L455)、[`arch/x86/include/asm/system.h:125`](arch/x86/include/asm/system.h#L125) |
| `include/linux/` | 任务、地址空间、文件分别由什么结构表示 | [`include/linux/sched.h:1193`](include/linux/sched.h#L1193)、[`include/linux/mm_types.h:222`](include/linux/mm_types.h#L222)、[`include/linux/fs.h:933`](include/linux/fs.h#L933) |
| `kernel/` | 谁创建任务、让它睡眠、选它运行 | [`kernel/fork.c:1403`](kernel/fork.c#L1403)、[`kernel/sched.c:4074`](kernel/sched.c#L4074) |
| `mm/` | 访问虚拟地址时怎样取得物理页 | [`mm/memory.c:3349`](mm/memory.c#L3349)、[`mm/page_alloc.c:2212`](mm/page_alloc.c#L2212) |
| `fs/`、`block/` | 同一个 `read()` 为什么有时只读内存，有时要等设备 | [`fs/read_write.c:306`](fs/read_write.c#L306)、[`block/blk-core.c:1634`](block/blk-core.c#L1634) |
| `net/`、`drivers/` | 数据包怎样唤醒应用，驱动如何接收策略请求 | [`net/core/dev.c:3768`](net/core/dev.c#L3768)、[`drivers/cpufreq/cpufreq.c:1523`](drivers/cpufreq/cpufreq.c#L1523) |
| `ipc/`、`kernel/futex.c` | 消息、共享内存和用户态锁各走哪条路径 | [`ipc/shm.c`](ipc/shm.c)、[`kernel/futex.c`](kernel/futex.c) |
| `lib/`、`scripts/`、`Documentation/` | 红黑树怎么操作，配置和索引怎么生成 | [`lib/rbtree.c`](lib/rbtree.c)、[`scripts/kconfig/Makefile`](scripts/kconfig/Makefile)、[`Documentation/zh_CN/HOWTO`](Documentation/zh_CN/HOWTO) |

**版本定位提示。** 本树的调度核心在 `kernel/sched.c`，CFS 在 `kernel/sched_fair.c`。这里直接读 `schedule()`。查地址空间时搜索 `mmap_sem`、`mm_rb` 和 `struct page`。在其他版本教程里遇到 `kernel/sched/core.c`、`__schedule()`、`mmap_lock`、`folio` 等名字时，先按职责找这份代码中的对应物。

<a id="pipe"></a>

## 2　一个字节怎样唤醒管道读者

### 2.1　把场景限制到能推演的程度

父进程创建匿名管道并 `fork()`，子进程只保留读端，父进程只保留写端。父进程先请求睡眠 20 ms，醒来写一个字节，再等待子进程退出。子进程读一个字节后退出。假设管道为空、仍有写端、读端是阻塞模式，期间没有中断读操作的信号。

```mermaid
sequenceDiagram
    participant R as 子进程 reader
    participant P as 管道与等待队列
    participant S as 调度器
    participant W as 父进程 init
    R->>P: read 请求一个字节
    P->>P: 管道为空，登记等待者
    P->>S: 解锁后调用 schedule
    S-->>R: 切出，记录 prev_state=S
    W->>P: 定时器唤醒父进程后写入 x
    P->>S: 唤醒读者并检查是否需要抢占
    S->>S: 选择下一个任务
    S-->>R: 切入，记录 next_pid
    R->>P: 重新加锁并检查数据
    P-->>R: 返回一个字节
```

图中的调度器表示内核执行的调度代码。它没有一个专门负责每次选人的用户线程。读者和写者会分别在自己的系统调用上下文里执行其中一部分。

### 2.2　先沿读端走，再换到写端

| 步骤 | 看哪一段 | 读完要能指出的变化 |
|---|---|---|
| 1. 从 fd 得到文件 | [`fs/read_write.c:402`](fs/read_write.c#L402) 的 `SYSCALL_DEFINE3(read, ...)` | `fget_light()` 取得 `struct file *`，后面用 `fput_light()` 配对 |
| 2. 找到管道的操作表 | [`fs/read_write.c:306`](fs/read_write.c#L306)、[`fs/pipe.c:856`](fs/pipe.c#L856) | `vfs_read()` 经 `.read = do_sync_read`，再由 `.aio_read = pipe_read` 进入管道代码 |
| 3. 判断读者是否要睡 | [`fs/pipe.c:349`](fs/pipe.c#L349)，特别看第 447 行附近 | 已有数据、没有写端、非阻塞、收到信号等情况都可能让流程提前返回 |
| 4. 登记等待者 | [`fs/pipe.c:90`](fs/pipe.c#L90)、[`kernel/wait.c:68`](kernel/wait.c#L68) | `prepare_to_wait()` 把等待项关联到 `pipe->wait` 并设置 `TASK_INTERRUPTIBLE` |
| 5. 让出 CPU | [`kernel/sched.c:4074`](kernel/sched.c#L4074) | 读者已放开管道锁。满足睡眠条件时 `deactivate_task()` 使其离开可运行集合 |
| 6. 切换到写者视角 | [`fs/pipe.c:462`](fs/pipe.c#L462)、[`include/linux/wait.h:189`](include/linux/wait.h#L189) | 写者提交数据，条件满足时调用 `wake_up_interruptible_sync_poll()` |
| 7. 沿回调找到目标 | [`kernel/sched.c:4376`](kernel/sched.c#L4376)、[`kernel/sched.c:4309`](kernel/sched.c#L4309)、[`kernel/wait.c:163`](kernel/wait.c#L163)、[`kernel/sched.c:4293`](kernel/sched.c#L4293) | `__wake_up_sync_key()` 经等待项的 `func` 调用 `autoremove_wake_function()` 和 `default_wake_function()` |
| 8. 让读者重新参与调度 | [`kernel/sched.c:2456`](kernel/sched.c#L2456)、[`kernel/sched.c:2417`](kernel/sched.c#L2417) | 常见成功路径中 `ttwu_activate()` 将其激活，随后记录唤醒事件并检查抢占 |
| 9. 读者真正继续 | [`kernel/sched.c:2827`](kernel/sched.c#L2827)、[`fs/pipe.c:90`](fs/pipe.c#L90) | 切回读者之后，它从之前的 `schedule()` 返回，执行 `finish_wait()` 和 `pipe_lock()`，回到循环取数据 |

最值得单独抄到笔记里的是 `pipe_wait()` 的顺序。

```c
prepare_to_wait(&pipe->wait, &wait, TASK_INTERRUPTIBLE);
pipe_unlock(pipe);
schedule();
finish_wait(&pipe->wait, &wait);
pipe_lock(pipe);
```

**为什么先登记再解锁？** 读者判断管道为空时持有管道锁。如果先放锁、过一会儿才登记，写者可能在间隙内写完并发出唤醒，那时还找不到读者。当前顺序让读者在放锁前就能被找到。即使写者赶在读者执行 `schedule()` 之前唤醒它，调度器也会重新查看任务状态。

**为什么恢复后还要再判断？** 等待队列告诉读者条件有可能变化。多个读者竞争时，字节可能已被别人取走。写端也可能已经全部关闭。

### 2.3　用一次真实记录算出两段延迟

以下取自实验 A 的一次单 vCPU 记录，只保留目标子进程的关键字段。初次创建时子进程还叫 `init`，它第一次执行后自行改名为 `reader`，所以按 **PID 811** 关联。每次启动的 PID 和时间戳都可能不同。

| 客户机时间（秒） | 事件和关键字段 | 对这个任务的解释 |
|---:|---|---|
| 1.128299 | `sched_wakeup_new`，`comm=init pid=811` | 新任务首次激活 |
| 1.129218 | `sched_switch`，`next_pid=811` | 首次切入，之后才会执行改名和读管道 |
| 1.129988 | `sched_switch`，`prev_pid=811 prev_state=S` | 读者以可中断睡眠状态切出，记作 A |
| 1.149650 | `sched_wakeup`，`comm=reader pid=811 success=1` | 写者成功唤醒读者，记作 B |
| 1.149777 | `sched_switch`，`next_pid=811` | 目标再次被选中，记作 C |

- **A 到 B** 等于 `(1.149650 − 1.129988) × 1000 = 19.662 ms`。本例已知读者在等管道，父进程开始定时睡眠的时刻早于 A。
- **B 到 C** 等于 `(1.149777 − 1.149650) × 10⁶ = 127 µs`。这是用事件估计的唤醒到切入延迟。
- **A 到 C** 共 `19.789 ms`。这一段只覆盖本次离开 CPU 的区间，完整 `read()` 还包括切出前、切入后的执行。

**读 trace 的三个细节。** 首先，`sched_wakeup` 的行首可能是 `init-1`，它表示唤醒代码的执行上下文。被唤醒的任务看事件负载中的 `pid`。其次，本版本 [`kernel/sched.c:2417`](kernel/sched.c#L2417) 的追踪点位于 `check_preempt_curr()` 和显式写入 `TASK_RUNNING` 之前。最后，`sched_switch` 在底层寄存器切换前发出。B 到 C 包含少量调度路径开销，不能当作精确的用户态恢复时间。

**自测。** 将读端改成非阻塞且保持管道为空、写端打开但没有正在等待的写者，读者会发生什么？从 [`fs/pipe.c:349`](fs/pipe.c#L349) 找到 `O_NONBLOCK` 分支。没有已读数据时返回 `-EAGAIN`。如果所有写端都关闭且管道已空，读取通常返回 0，表示 EOF。两者都不需要沿上图一直睡到有数据。

<a id="plan"></a>

## 3　八周学习计划

建议每周安排 5 次，每次 60～90 分钟。前四次依次做定位、推演、验证、对照，最后一次关掉源码凭记忆复述，再回来核对。已有经验可以按验收题跳过某一周。

| 周次 | 第 1～2 次 | 第 3～4 次 | 第 5 次交付与验收题 |
|---|---|---|---|
| 第 1 周　入口与工具 | 跑第 1 章，复述管道读端 | 读 `start_kernel()` 和 `rest_init()`，完成实验 A | 一张启动图和三条 trace。谁先成为 PID 1，何时执行 `/init`？ |
| 第 2 周　进程 | 读 `task_struct` 和 `do_fork()` | 比较 `CLONE_VM`、`CLONE_FILES`，读 `execve` 和 `wait4` | 一张资源共享表。为什么父子分别关掉一个 fd 后仍能通信？ |
| 第 3 周　调度 | 阅读 `schedule()` 和上下文切换 | 手算权重，追 `update_curr()` 和 `pick_next_entity()` | 标注一次完整切换。一次 `schedule()` 是否必然切换任务？ |
| 第 4 周　等待与事件 | 比较管道、定时器、互斥锁的等待方式 | 再做实验 A，把睡眠请求从 20 ms 改为 50 ms | 对比两组 A、B、C。变长的是哪一段？为什么？ |
| 第 5 周　内存 | 对照 `mm_struct`、VMA 和页表，追首次访问 | 读 `copy_one_pte()` 和 `do_wp_page()`，做实验 B | 一张写入与只读差值表。为何轻微缺页也会消耗 CPU？ |
| 第 6 周　I/O | 比较管道和 Ext3 的 `file_operations` | 追页缓存命中、预读、提交及完成，补直接回收 | 画两条 `read()` 路径。为何读取很慢时未必有块设备请求？ |
| 第 7 周　多核与电源 | 读 `select_task_rq_fair()` 和负载均衡 | 对照 CPUFreq、CPUIdle，可选读网络收包 | 一张因果表。任务已经被唤醒，哪些信息还能解释迟迟没切入？ |
| 第 8 周　性能分析 | 选第 12 章一种场景，先写两个可能解释 | 收集事件，找一个支持证据和一个反例 | 交一页报告，明确时间边界、实验条件、证据、局限和下一项验证 |

**每次 60 分钟的分配建议。** 用 5 分钟写问题，10 分钟定位入口与对象，25 分钟跟一条成功路径，10 分钟看一条提前返回或失败路径，最后 10 分钟画出状态变化。每次结束留一个明确的下一步，例如“明天从 `curr->func` 找到等待项初始化处”。

**如果每天只有半小时。** 先做第 2、3、4 周的核心任务和实验 A，再补启动、内存和 I/O。若只为解决一个具体问题，可按下表选择。

| 看到的现象 | 先读 | 先排除的误判 |
|---|---|---|
| 应用主线程很晚才运行 | 第 2、7、8 章 | 把睡眠当成可运行排队 |
| 新进程启动后第一次修改大量数据变慢 | 第 6、9、15 章 | 把所有缺页都当成磁盘读取 |
| 文件读取偶发长尾 | 第 8、9、10 章 | 仅凭 `D` 状态就认定存储慢 |
| 加了性能请求，耗时变化很小 | 第 7、11、12 章 | 只看请求参数就断言硬件行为 |
| 想写第一个驱动 | 第 5、8、11 章 | 看到了注册函数就默认设备已经匹配成功 |

<a id="method"></a>

## 4　先找对象，再找改变它的那一行

### 4.1　先补六种常见的 C 写法

| 写法 | 项目内练习 | 学到什么程度可以继续 |
|---|---|---|
| 嵌入结构体、`container_of` | 对照 [`include/linux/kernel.h:613`](include/linux/kernel.h#L613) 与 [`kernel/hrtimer.c:1463`](kernel/hrtimer.c#L1463) | 从 `struct hrtimer *` 推回包住它的 `struct hrtimer_sleeper *` |
| 侵入式链表 | [`include/linux/list.h:350`](include/linux/list.h#L350)、[`include/linux/list.h:422`](include/linux/list.h#L422)、[`kernel/sched.c:4309`](kernel/sched.c#L4309) | 能指出等待队列的表头、节点以及节点属于哪个对象 |
| 函数指针表 | [`include/linux/sched.h:1056`](include/linux/sched.h#L1056) 和 [`kernel/sched_fair.c:4237`](kernel/sched_fair.c#L4237) | 能把 `class->pick_next_task` 解析到当前调度类的实现 |
| 宏与条件编译 | [`include/linux/syscalls.h`](include/linux/syscalls.h)、[`include/linux/wait.h:599`](include/linux/wait.h#L599) | 能找出 `sys_read` 的宏定义来源和默认唤醒函数 |
| 引用计数与资源清理 | [`kernel/fork.c:994`](kernel/fork.c#L994)、[`fs/open.c:991`](fs/open.c#L991) | 沿一个 `goto` 标签反向列出已经取得、需要归还的资源 |
| 每 CPU 数据 | [`kernel/sched.c:447`](kernel/sched.c#L447)，搜索 `DEFINE_PER_CPU_SHARED_ALIGNED` 和 `cpu_rq` | 知道正在查看哪个 CPU 的队列，区分当前 CPU 与目标 CPU |

### 4.2　三种跳转失效时的查法

```bash
# 1. 系统调用由宏生成，直接搜宏参数
git grep -n 'SYSCALL_DEFINE3(read,' -- fs/read_write.c

# 2. 函数指针没有直接调用者，找赋值和注册点
git grep -nE '\.pick_next_task[[:space:]]*=|->pick_next_task\(' -- 'kernel/sched*.c'
git grep -nE '\.aio_read[[:space:]]*=' -- fs/pipe.c fs/ext3/file.c

# 3. 检查一个源文件是否被其他 C 文件直接包含
git grep -n 'include "sched_.*\.c"' -- kernel/sched.c
git grep -n 'sched\.o' -- kernel/Makefile
```

如果一个函数展开后仍然难读，在第 13 章的独立副本里生成预处理文件，搜索 `sys_read` 或 `pick_next_task_fair`。预处理结果适合回答“这个配置到底留下哪段代码”，原始源文件更适合读注释和控制流。

### 4.3　给关键函数写六行笔记

以 `try_to_wake_up()` 为例。

| 问题 | 笔记 |
|---|---|
| 谁调用 | 管道等待项的默认唤醒函数，定时器路径也可经 `wake_up_process()` 到达 |
| 操作谁 | 参数 `p` 指向目标任务，当前执行者可能是另一个任务，也可能处于中断上下文 |
| 进入前提 | 目标状态与允许唤醒的状态掩码有交集 |
| 修改什么 | 可能选择目标 CPU、激活调度实体、请求重调度并更新任务状态 |
| 谁保护 | 观察 `task_rq_lock()`、`TASK_WAKING`、旧队列解锁与目标队列加锁的次序 |
| 怎样验证 | 对照 `sched_wakeup.success`、`target_cpu` 与目标的下一次 `sched_switch.next_pid` |

第一次读不要求理解每个 `#ifdef`。读完主路径后主动找一个反例。例如 `p->se.on_rq` 已为真时，函数会跳到 `out_running`，从而可能发出 `success=0` 的事件。一次唤醒函数调用、一次成功激活、一次真正执行是三个不同的计数。

[返回目录](#toc) · [接下来追踪开机后的第一个进程](#boot)

<a id="boot"></a>

## 5　从架构入口到第一个用户程序

**核心问题。** CPU 从哪一段代码进入通用内核？什么时候能创建和切换任务？为什么内核先创建 PID 1，却让它等另一个内核线程？

### 5.1　第一遍从 C 函数开始，第二遍补汇编

压缩镜像的早期引导和解压先略过。从解压后的内核入口 [`arch/x86/kernel/head_64.S:46`](arch/x86/kernel/head_64.S#L46) 看 `startup_64`，沿 `secondary_startup_64`、`initial_code` 找到 [`arch/x86/kernel/head64.c:56`](arch/x86/kernel/head64.c#L56) 的 `x86_64_start_kernel()`。它最终在第 124 行调用 [`init/main.c:456`](init/main.c#L456) 的 `start_kernel()`。

| 在 `init/main.c` 中的顺序 | 先回答什么 |
|---|---|
| [`init/main.c:488`](init/main.c#L488) `setup_arch()` | 命令行、架构和内存布局的信息如何传给后续代码 |
| [`init/main.c:511`](init/main.c#L511) `mm_init()` | 哪些基本内存管理能力要先准备好 |
| [`init/main.c:517`](init/main.c#L517) `sched_init()` | 在 [`kernel/sched.c:8119`](kernel/sched.c#L8119) 找每 CPU 队列与初始任务的设置 |
| [`init/main.c:534`](init/main.c#L534) 到 [`init/main.c:558`](init/main.c#L558) | 中断、定时器、时间和控制台按什么顺序就绪 |
| [`init/main.c:605`](init/main.c#L605) `vfs_caches_init()` | 后面查路径、打开文件会用到哪些缓存 |
| [`init/main.c:625`](init/main.c#L625) `rest_init()` | 从启动任务的连续执行转向多个可调度任务 |

### 5.2　把三个执行者分开画

```mermaid
flowchart TD
    A["启动 CPU 上的初始任务"] --> B["rest_init"]
    B --> C["先创建 PID 1，进入 kernel_init"]
    B --> D["再创建 kthreadd"]
    D --> E["启动任务记录 kthreadd_task 并 complete"]
    C --> F["等待 kthreadd_done"]
    E --> F
    E --> G["启动任务调用 schedule，随后进入 cpu_idle"]
    F --> H["SMP 初始化与 do_basic_setup"]
    H --> I["打开控制台并检查 /init"]
    I --> J["init_post 与 run_init_process"]
```

- **启动任务。** 静态对象见 [`arch/x86/kernel/init_task.c:31`](arch/x86/kernel/init_task.c#L31)。在 [`init/main.c:347`](init/main.c#L347) 里它创建两个任务、发出完成通知，之后进入 [`arch/x86/kernel/process_64.c:108`](arch/x86/kernel/process_64.c#L108) 的空闲循环。
- **PID 1。** [`init/main.c:776`](init/main.c#L776) 先等待 `kthreadd_done`，保证需要创建其他内核线程时依赖已就绪。完成通知可以早于等待发生，读 [`kernel/sched.c:4492`](kernel/sched.c#L4492) 理解为什么信号不会因此丢失。
- **kthreadd。** 在 [`kernel/kthread.c`](kernel/kthread.c) 搜 `kthreadd` 和 `create_kthread`，区分提出创建请求的线程和实际创建内核线程的执行者。

### 5.3　内核怎样找到实验里的 `/init`

[`init/main.c:710`](init/main.c#L710) 的 `do_basic_setup()` 会调用 `do_initcalls()`。[`init/main.c:695`](init/main.c#L695) 遍历链接阶段放在特定区间中的初始化函数指针。回到 `kernel_init()`，先打开 `/dev/console` 并复制文件描述符，再检查早期用户空间程序。

本实验的 `-initrd` 提供一个 cpio 归档，`rdinit=/init` 指明早期程序。能访问 `/init` 时进入 [`init/main.c:738`](init/main.c#L738) 的 `init_post()`，再经 [`init/main.c:729`](init/main.c#L729) 的 `run_init_process()` 执行程序。常规根文件系统的其他候选包括 `/sbin/init`、`/etc/init`、`/bin/init` 和 `/bin/sh`。实验中 PID 1 一直保留，结束后在 `pause` 中等待宿主关闭虚拟机。

**练习。** 在实验 A 的临时 `run.sh` 副本中，将 `quiet` 换成 `initcall_debug loglevel=8`，必要时延长超时。读 [`init/main.c:644`](init/main.c#L644)，然后在完整串口日志中找 `initcall ... returned ... after ... usecs`。挑一个初始化函数追到注册宏。日志量本身会影响启动时间，勿把开关前后的绝对差值全部算到该函数上。

<a id="process"></a>

## 6　系统调用与进程的创建、执行和退出

### 6.1　先认清一个任务拥有哪些信息

以 [`include/linux/sched.h:1193`](include/linux/sched.h#L1193) 的 `struct task_struct` 为中心，按需要查看字段。

| 字段 | 应该追到哪里 | 它能回答的问题 |
|---|---|---|
| `pid`、`tgid`、`real_parent`、`group_leader` | [`kernel/fork.c:1187`](kernel/fork.c#L1187) 及之后的初始化 | 这个任务属于哪个线程组，谁是父任务 |
| `state`、`exit_state`、`nvcsw`、`nivcsw` | [`kernel/sched.c:4074`](kernel/sched.c#L4074)、[`kernel/exit.c:821`](kernel/exit.c#L821) | 当前能否被调度，是否已退出，发生过哪些切换 |
| `sched_class`、`se`、`rt`、`static_prio` | [`kernel/sched.c:2629`](kernel/sched.c#L2629) | 使用哪种调度策略，优先级和权重从哪里来 |
| `mm`、`active_mm` | [`kernel/fork.c:729`](kernel/fork.c#L729)、[`kernel/sched.c:2954`](kernel/sched.c#L2954) | 任务是否拥有用户地址空间，切换时使用哪个地址空间 |
| `files`、`fs` | [`kernel/fork.c:798`](kernel/fork.c#L798)、[`kernel/fork.c:778`](kernel/fork.c#L778) | 描述符表、当前目录和根目录是否共享 |
| `signal`、`sighand` | [`kernel/fork.c:896`](kernel/fork.c#L896)、[`kernel/fork.c:850`](kernel/fork.c#L850) | 线程组级信息和信号处理方式如何组织 |

内核调度的是任务。看某个应用的线程时，先固定目标 TID，再讨论所属进程或线程组。调度事件里的 `pid` 对应具体任务，不能把同名线程合成一条时间线。

### 6.2　用两种系统调用学会找入口

1. 从 [`arch/x86/kernel/entry_64.S:455`](arch/x86/kernel/entry_64.S#L455) 的 `ENTRY(system_call)` 开始，找第 487 行按系统调用号索引 `sys_call_table` 的指令。
2. 在 [`arch/x86/include/asm/unistd_64.h:16`](arch/x86/include/asm/unistd_64.h#L16) 找 `__NR_read` 对应的 `sys_read`。回到 [`fs/read_write.c:402`](fs/read_write.c#L402) 的宏定义，连接第 2 章。
3. 再看 [`arch/x86/include/asm/unistd_64.h:137`](arch/x86/include/asm/unistd_64.h#L137)。`fork` 先到 `stub_fork`，[`arch/x86/kernel/entry_64.S:691`](arch/x86/kernel/entry_64.S#L691) 再转到 [`arch/x86/kernel/process.c:235`](arch/x86/kernel/process.c#L235) 的 `sys_fork()`，它调用 `do_fork()`。

实验 A 直接调用 x86-64 的 `fork` 系统调用，所以这条路线可以直接对照。分析其他用户库时，应先确认它实际发出的系统调用。

### 6.3　`fork()` 的三步

**第一步，创建任务。** [`kernel/fork.c:1403`](kernel/fork.c#L1403) 的 `do_fork()` 进入 [`kernel/fork.c:994`](kernel/fork.c#L994) 的 `copy_process()`。先检查标志组合，用 [`kernel/fork.c:253`](kernel/fork.c#L253) 的 `dup_task_struct()` 建立新任务，再调用 `sched_fork()` 初始化调度信息。第一遍标出所有 `copy_*` 调用即可。

**第二步，决定共享边界。** 分开看以下几个标志。表格只说明单个标志的作用，合法组合由 `copy_process()` 开头的检查决定。

| 标志 | 设置时 | 普通 `fork()` 的典型行为 |
|---|---|---|
| `CLONE_VM` | 共享同一个 `mm_struct` | 新建地址空间，可写私有页通常先通过写时复制共享 |
| `CLONE_FILES` | 共享文件描述符表 | 复制描述符表，已有表项仍可引用同一 `struct file` |
| `CLONE_FS` | 共享根目录、当前目录、umask 等 | 复制文件系统上下文 |
| `CLONE_SIGHAND` | 共享信号处理表 | 复制信号处理设置 |
| `CLONE_THREAD` | 加入同一线程组 | 新建线程组，子任务拥有自己的 TGID |

这解释了管道实验中为什么父子可以各自关闭一个 fd。两张表中的槽位独立，保留下来的描述符仍指向连接同一个管道的文件对象。若读者自己也保留一个写端，其他写端全关后它仍可能等不到 EOF。

**第三步，准备执行。** [`arch/x86/kernel/process_64.c:255`](arch/x86/kernel/process_64.c#L255) 的 `copy_thread()` 设置子任务的寄存器和栈。返回 `do_fork()` 后对照 [`kernel/fork.c:1444`](kernel/fork.c#L1444) 的创建事件与 [`kernel/fork.c:1467`](kernel/fork.c#L1467) 的 `wake_up_new_task()`。之后才有机会通过 `sched_switch` 看到它真正切入。

### 6.4　`execve()`、`exit()` 和 `wait4()` 怎么衔接

- 执行新程序时，从 [`arch/x86/kernel/process.c:306`](arch/x86/kernel/process.c#L306) 追到 [`fs/exec.c:1379`](fs/exec.c#L1379) 的 `do_execve()`，经 [`fs/exec.c:1304`](fs/exec.c#L1304) 的 `search_binary_handler()` 选择格式处理器。ELF 程序看 [`fs/binfmt_elf.c:559`](fs/binfmt_elf.c#L559)。对单线程进程，成功执行后保留 PID，程序映像发生替换。
- 退出时读 [`kernel/exit.c:903`](kernel/exit.c#L903) 的 `do_exit()`，重点标出 `exit_mm()`、`exit_files()` 和 `exit_notify()`。普通可等待子进程退出后，可能有一段时间保留退出状态供父进程读取。
- 等待时读 [`kernel/exit.c:1753`](kernel/exit.c#L1753) 的 `wait4` 和 [`kernel/exit.c:1628`](kernel/exit.c#L1628) 的 `do_wait()`，追到 [`kernel/exit.c:1199`](kernel/exit.c#L1199) 的 `wait_task_zombie()` 与 [`kernel/exit.c:167`](kernel/exit.c#L167) 的 `release_task()`。区分释放地址空间和回收最后的任务记录。

**验收。** 关掉编辑器，从一张白纸画出 `fork` 返回前创建了哪些对象、子进程第一次运行的证据、父进程在哪里等它退出。再回到 `copy_process()`，任选一个资源分配失败分支，列出按相反顺序执行的清理步骤。

<a id="sched"></a>

## 7　调度器与 CFS 如何决定谁先运行

先读 [`Documentation/scheduler/sched-design-CFS.txt`](Documentation/scheduler/sched-design-CFS.txt) 的前两节。沿着四个问题读代码。谁有资格运行？在哪颗 CPU 上运行？同一队列里选谁？最后如何切换过去？

### 7.1　五个对象和三种容易混淆的状态

| 对象 | 关键字段 | 它描述什么 |
|---|---|---|
| [`include/linux/sched.h:1193`](include/linux/sched.h#L1193) `task_struct` | `state`、`sched_class`、`se` | 一个任务的状态和策略 |
| [`include/linux/sched.h:1142`](include/linux/sched.h#L1142) `sched_entity` | `load.weight`、`vruntime`、`sum_exec_runtime`、`on_rq`、`run_node` | 公平调度中的核算单位 |
| [`kernel/sched.c:447`](kernel/sched.c#L447) `rq` | `lock`、`curr`、`nr_running`、`cfs`、`rt` | 一个 CPU 的运行队列，定义处见 [`kernel/sched.c:558`](kernel/sched.c#L558) |
| [`kernel/sched.c:309`](kernel/sched.c#L309) `cfs_rq` | `curr`、`tasks_timeline`、`rb_leftmost`、`min_vruntime` | 某一层公平调度队列的候选实体和记账基准 |
| [`include/linux/sched.h:1056`](include/linux/sched.h#L1056) `sched_class` | `enqueue_task`、`pick_next_task`、`task_tick` 等 | 核心调度逻辑如何调用具体策略 |

- **可以运行。** [`include/linux/sched.h:182`](include/linux/sched.h#L182) 里 `TASK_RUNNING` 的值是 0。它同时覆盖正在运行和等 CPU 的情况。
- **参与队列记账。** `se.on_rq` 表示实体在调度队列中的记账状态。当前实体运行时可保持 `on_rq=1`，其红黑树节点却已被摘下。
- **此刻正在执行。** 调度器用 `rq->curr` 记录当前任务。分析 trace 时看某 CPU 上目标任务切入与切出之间的区间，还要考虑中断占用。

### 7.2　逐段读 `schedule()`

打开 [`kernel/sched.c:4074`](kernel/sched.c#L4074)，只给以下位置打书签。

| 顺序 | 定位语句 | 要问的问题 |
|---|---|---|
| 1 | `prev = rq->curr`，随后取得 `rq->lock` | 当前 CPU 和前一任务是谁，哪些操作处于运行队列锁保护下 |
| 2 | `if (prev->state && ...)` | 任务准备睡眠吗？有待处理信号时是否会恢复 `TASK_RUNNING`？ |
| 3 | [`kernel/sched.c:4113`](kernel/sched.c#L4113) `deactivate_task(...)` | 确认要睡眠后，哪个调度类负责出队？被抢占但仍可运行的任务也走这里吗？ |
| 4 | `idle_balance()`、`put_prev_task()` | 空队列能否从别处获得任务？当前实体是否应回到候选集合？ |
| 5 | [`kernel/sched.c:4134`](kernel/sched.c#L4134) `next = pick_next_task(rq)` | 为什么可以先试公平调度类？失败后如何遍历其他调度类？ |
| 6 | [`kernel/sched.c:4143`](kernel/sched.c#L4143) `context_switch(...)` | 只有 `prev != next` 才切换。相同时解锁并继续 |
| 7 | `if (need_resched()) goto need_resched` | 离开本轮时是否又有重调度请求？ |

[`kernel/sched.c:4047`](kernel/sched.c#L4047) 的快速路径检查 `rq->nr_running == rq->cfs.nr_running`，先试公平类。通用路径沿 `.next` 遍历，当前版本依次为 [`kernel/sched_stoptask.c:82`](kernel/sched_stoptask.c#L82) 的 stop、[`kernel/sched_rt.c:1762`](kernel/sched_rt.c#L1762) 的 rt、[`kernel/sched_fair.c:4237`](kernel/sched_fair.c#L4237) 的 fair 和 [`kernel/sched_idletask.c:74`](kernel/sched_idletask.c#L74) 的 idle。实时任务单独看 [`kernel/sched_rt.c:1111`](kernel/sched_rt.c#L1111) 和 [`kernel/sched_rt.c:1713`](kernel/sched_rt.c#L1713)，比较 FIFO 与 RR 的时间片处理。

### 7.3　CFS 的账怎么算

先把范围缩到同一 CPU、同一调度组、普通公平调度任务。[`kernel/sched_fair.c:573`](kernel/sched_fair.c#L573) 的 `update_curr()` 计算本次实际执行增量，[`kernel/sched_fair.c:553`](kernel/sched_fair.c#L553) 的 `__update_curr()` 更新实际时间和虚拟时间。[`kernel/sched_fair.c:478`](kernel/sched_fair.c#L478) 决定权重对增量的影响。可以用以下近似式手算，具体代码采用整数计算。

```text
虚拟运行时间增量 ≈ 实际运行时间增量 × 1024 / 实体权重
理想长期 CPU 份额 ≈ 本任务权重 / 同层持续竞争的总权重
```

权重见 [`kernel/sched.c:1373`](kernel/sched.c#L1373)。假设只有下面两个任务持续占用同一 CPU。

| 任务 | nice | 权重 | 各自实际运行 3 ms 后的虚拟时间增量 | 理想长期份额 |
|---|---:|---:|---:|---:|
| A | 0 | 1024 | 3.00 ms | 75.35% |
| B | +5 | 335 | 约 9.17 ms | 24.65% |

B 的虚拟时间增长得快，因此让它实际运行较短的时间，两者的虚拟进度就可能接近。这个比例适用于给定假设。加入组调度、频繁睡眠、异构 CPU、实时任务后，需要重新分析。`vruntime` 也不能用来表示一次唤醒排队了多久。

### 7.4　红黑树的五个关键动作

1. **入队。** [`kernel/sched_fair.c:1320`](kernel/sched_fair.c#L1320) `enqueue_task_fair()` 逐层处理调度实体，[`kernel/sched_fair.c:969`](kernel/sched_fair.c#L969) `enqueue_entity()` 处理记账和位置。实际插入看 [`kernel/sched_fair.c:366`](kernel/sched_fair.c#L366)。
2. **确定相对位置。** [`kernel/sched_fair.c:342`](kernel/sched_fair.c#L342) 维护单调前进的 `min_vruntime`。[`kernel/sched_fair.c:935`](kernel/sched_fair.c#L935) 的 `place_entity()` 分开处理初次放置与睡眠后返回，避免长期休眠无限积累优势。
3. **选候选者。** [`kernel/sched_fair.c:1170`](kernel/sched_fair.c#L1170) `pick_next_entity()` 先取得最左实体，再检查 `skip`、`last`、`next` 和公平性约束。最左节点是基准，实际选中者可能不同。
4. **切入。** [`kernel/sched_fair.c:1916`](kernel/sched_fair.c#L1916) `pick_next_task_fair()` 从队列逐层向下选。[`kernel/sched_fair.c:1131`](kernel/sched_fair.c#L1131) 的 `set_next_entity()` 将运行实体从候选树摘下并设置 `curr`。
5. **切出。** [`kernel/sched_fair.c:1202`](kernel/sched_fair.c#L1202) 的 `put_prev_entity()` 查看 `on_rq`，仍可运行的实体会重新放回树中。真正睡眠的实体等后续唤醒重新入队。

**画图练习。** 画 A、B、C 三个实体，让 A 正在运行，B、C 在树上。先模拟 A 时间用完但仍可运行，再模拟 A 阻塞读管道。两张图里都画出 `curr`、树节点和 `on_rq`。若两张图完全一样，回到 `deactivate_task()` 和 `put_prev_entity()` 检查出队条件。

### 7.5　什么时候请求换人，什么时候真的换人

| 触发源 | 建议跟读的路径 | 关注点 |
|---|---|---|
| 时钟 tick | [`kernel/timer.c:1296`](kernel/timer.c#L1296) `update_process_times` → [`kernel/sched.c:3910`](kernel/sched.c#L3910) `scheduler_tick` → [`kernel/sched_fair.c:4063`](kernel/sched_fair.c#L4063) `task_tick_fair` → [`kernel/sched_fair.c:1221`](kernel/sched_fair.c#L1221) `entity_tick` | 在 [`kernel/sched_fair.c:1091`](kernel/sched_fair.c#L1091) 看实际运行量、理想份额和粒度判断 |
| 唤醒 | [`kernel/sched.c:2098`](kernel/sched.c#L2098) `check_preempt_curr` → [`kernel/sched_fair.c:1854`](kernel/sched_fair.c#L1854) `check_preempt_wakeup` → [`kernel/sched_fair.c:1813`](kernel/sched_fair.c#L1813) `wakeup_preempt_entity` | 刚唤醒的实体相对当前实体是否足够落后 |
| 主动等待 | [`fs/pipe.c:90`](fs/pipe.c#L90) 或 [`kernel/hrtimer.c:1483`](kernel/hrtimer.c#L1483) | 当前任务自行设置睡眠状态并调用 `schedule()` |

前两条路径可能经 [`kernel/sched.c:1149`](kernel/sched.c#L1149) 的 `resched_task()` 请求重新调度。还要等到能执行调度的时机，且选出的任务发生变化，才有实际的切换。读 [`kernel/sched_fair.c:494`](kernel/sched_fair.c#L494) 和 [`kernel/sched_fair.c:513`](kernel/sched_fair.c#L513)，回答为何可运行实体足够多时调度周期会拉长。

### 7.6　切换时到底换了什么

[`kernel/sched.c:2954`](kernel/sched.c#L2954) 的 `context_switch()` 分三段看。

- `prepare_task_switch()` 做统计与追踪。[`kernel/sched.c:2827`](kernel/sched.c#L2827) 是第 2 章所用的切换事件发出点。
- 地址空间部分检查 `next->mm`。用户任务可能进入 [`arch/x86/include/asm/mmu_context.h:33`](arch/x86/include/asm/mmu_context.h#L33) 的 `switch_mm()`。内核线程常借用 `active_mm` 并进入惰性 TLB 处理。同进程线程间切换可共用地址空间。
- [`arch/x86/include/asm/system.h:125`](arch/x86/include/asm/system.h#L125) 的 `switch_to` 切换内核栈并调用 [`arch/x86/kernel/process_64.c:373`](arch/x86/kernel/process_64.c#L373) 的 `__switch_to()`。普通恢复路径在切入任务的栈上继续，收尾读 [`kernel/sched.c:2845`](kernel/sched.c#L2845) 的 `finish_task_switch()`。新任务的首次返回还要留意 `ret_from_fork`。

**多核进阶。** 唤醒时在哪里放置任务看 [`kernel/sched_fair.c:1660`](kernel/sched_fair.c#L1660)。周期均衡看 [`kernel/sched_fair.c:4002`](kernel/sched_fair.c#L4002) 和 [`kernel/sched_fair.c:3838`](kernel/sched_fair.c#L3838)，空闲均衡看 [`kernel/sched_fair.c:3451`](kernel/sched_fair.c#L3451)，实际迁移决策再追 [`kernel/sched_fair.c:3295`](kernel/sched_fair.c#L3295)。实验 A 用单 CPU，无法验证跨核路径。扩展到两颗 vCPU 时，同时记录 `sched_migrate_task`，核实时间戳可以跨 CPU 比较后再相减。

<a id="wait"></a>

## 8　等待队列、锁、中断与定时器

### 8.1　把三种等待放在一起读

| 场景 | 等待的条件 | 谁改变条件 | 等待处与唤醒处 |
|---|---|---|---|
| 空管道读取 | 有数据，或写端等状态变化 | 写入者、关闭方 | [`fs/pipe.c:90`](fs/pipe.c#L90)、[`fs/pipe.c:626`](fs/pipe.c#L626) |
| `nanosleep` | 定时到期，或提前收到信号 | 定时器回调、信号发送者 | [`kernel/hrtimer.c:1483`](kernel/hrtimer.c#L1483)、[`kernel/hrtimer.c:1463`](kernel/hrtimer.c#L1463) |
| 用户空间锁竞争进入 futex | 指定地址的值满足等待条件，随后有人唤醒 | 用户态同步协议中的释放者 | [`kernel/futex.c:1827`](kernel/futex.c#L1827)、[`kernel/futex.c:1716`](kernel/futex.c#L1716)、[`kernel/futex.c:932`](kernel/futex.c#L932) |

实验 A 的父进程从 [`kernel/hrtimer.c:1590`](kernel/hrtimer.c#L1590) 发出睡眠请求。`hrtimer_init_sleeper()` 把回调设为 `hrtimer_wakeup`。到期时回调调用 [`kernel/sched.c:2588`](kernel/sched.c#L2588) 的 `wake_up_process()`。父进程被调度后才能写管道，写管道又触发子进程的唤醒。由此可以追到两次不同的唤醒，分析时不要把父进程的唤醒时间当作子进程的 B 点。

### 8.2　分析锁先问能不能睡眠

| 机制 | 使用场景 | 第一次阅读重点 |
|---|---|---|
| 自旋锁 | 需要保护很短的共享状态更新，持锁期间不能睡眠 | [`kernel/sched.c:4074`](kernel/sched.c#L4074) 中的 `raw_spin_lock_irq`，关注谁解锁、是否需要管理本地中断 |
| 互斥锁 | 能睡眠的任务上下文里竞争独占资源 | [`kernel/mutex.c:83`](kernel/mutex.c#L83)、[`kernel/mutex.c:399`](kernel/mutex.c#L399)，比较快速路径与慢速等待 |
| 读写信号量 | 多读者与独占写者 | [`include/linux/mm_types.h:242`](include/linux/mm_types.h#L242) 的 `mmap_sem`，在页错误处理中找到读锁 |
| 完成量 | 一个阶段必须等另一个阶段完成 | [`init/main.c:363`](init/main.c#L363) 和 [`init/main.c:781`](init/main.c#L781) 的 `kthreadd_done` |
| RCU | 读者遍历正在被并发更新的对象 | 先读 [`Documentation/RCU/whatisRCU.txt`](Documentation/RCU/whatisRCU.txt)，区分移除引用与延后释放 |

**练习。** 对 `pipe_wait()` 标出管道锁和等待队列内部自旋锁各自保护的对象。假设读者不放开管道锁就等待数据，写者需要同一把锁才能写入，双方将无法推进。沿 [`kernel/wait.c:68`](kernel/wait.c#L68) 读到返回处，确认等待队列锁在 `schedule()` 前已经释放。

### 8.3　分清事件在哪种上下文里执行

| 执行位置 | 代表入口 | 可以做什么 |
|---|---|---|
| 硬中断的普通处理路径 | [`arch/x86/kernel/irq.c:175`](arch/x86/kernel/irq.c#L175) → 按中断类型分派，例如 [`kernel/irq/chip.c:429`](kernel/irq/chip.c#L429) → [`kernel/irq/handle.c:173`](kernel/irq/handle.c#L173) | 处理紧急工作、确认设备状态、安排后续处理，不能阻塞睡眠 |
| 软中断 | [`kernel/softirq.c:334`](kernel/softirq.c#L334) 查看中断返回时的检查，[`kernel/softirq.c:207`](kernel/softirq.c#L207) 读分派循环 | 处理待办的软中断，仍需遵守不可睡眠的约束。还要考虑 `ksoftirqd` 接手的情况 |
| 工作队列 | [`kernel/workqueue.c:1066`](kernel/workqueue.c#L1066) 提交，[`kernel/workqueue.c:1931`](kernel/workqueue.c#L1931) 和 [`kernel/workqueue.c:1796`](kernel/workqueue.c#L1796) 执行 | 普通 worker 在任务上下文运行，满足锁与上下文条件时可以睡眠 |

**性能练习。** 某线程在一段时间内没有被切出，是否代表它始终在跑自己的用户代码？去 [`include/trace/events/irq.h`](include/trace/events/irq.h) 找硬中断和软中断的进入、退出事件，与该 CPU 的线程时间线叠在一起。嵌套区间合并后再计时，避免重复扣除。

[返回目录](#toc) · [接下来追踪一次内存访问](#mm)

<a id="mm"></a>

## 9　从一个虚拟地址追到物理页

**先把四个问题分开。** 这个地址允许访问吗？当前是否已建立映射？数据在内存还是需要读入？如果需要新物理页，分配器能否立即满足？

### 9.1　先认对象，再跟一次缺页

| 对象 | 定义和关键字段 | 应回答的问题 |
|---|---|---|
| `mm_struct` | [`include/linux/mm_types.h:222`](include/linux/mm_types.h#L222)，`mmap`、`mm_rb`、`pgd`、`mmap_sem` | 哪些虚拟区间属于这个地址空间，页表根在哪 |
| `vm_area_struct` | [`include/linux/mm_types.h:130`](include/linux/mm_types.h#L130)，`vm_start`、`vm_end`、`vm_flags`、`vm_file`、`vm_ops` | 这段地址的权限和后备对象是什么 |
| 页表项 PTE | [`mm/memory.c:3293`](mm/memory.c#L3293)，`pte_present`、`pte_none`、`pte_write` | 这次访问为何需要内核介入 |
| `struct page` | [`include/linux/mm_types.h:34`](include/linux/mm_types.h#L34)，`flags`、`mapping`、`index`、引用信息 | 内核怎样描述和跟踪一个页 |

把 `mmap()` 与第一次访问分开。映射入口见 [`arch/x86/kernel/sys_x86_64.c:21`](arch/x86/kernel/sys_x86_64.c#L21) 和 [`mm/mmap.c:979`](mm/mmap.c#L979)。建立 VMA 后，许多映射允许等实际访问时再建立具体页表项。若只是成功申请一大段地址，不能据此推断已经占用了等量物理内存。

在 [`arch/x86/mm/fault.c:959`](arch/x86/mm/fault.c#L959) 的 `do_page_fault()` 阅读一次普通用户态缺页。先找故障地址，检查 [`arch/x86/mm/fault.c:1090`](arch/x86/mm/fault.c#L1090) 的 `find_vma()` 以及后续地址范围、扩栈和权限判断。[`mm/mmap.c:1606`](mm/mmap.c#L1606) 可能返回地址之后的候选 VMA，返回非空仍要检查 `vm_start`。接着看 [`arch/x86/mm/fault.c:1133`](arch/x86/mm/fault.c#L1133) 的 `handle_mm_fault()`。

```mermaid
flowchart TD
    A["用户访问触发页错误"] --> B{"VMA 和权限检查通过？"}
    B -- "否" --> C["错误处理，可能给进程发信号"]
    B -- "是" --> D["handle_mm_fault 走到普通 PTE"]
    D --> E{"页表项的情况"}
    E -- "空项，匿名映射" --> F["do_anonymous_page"]
    E -- "空项，有文件 fault 回调" --> G["do_linear_fault"]
    E -- "换出项" --> H["do_swap_page"]
    E -- "页已在，写入但 PTE 只读" --> I["do_wp_page"]
    I --> J{"页面能否安全复用？"}
    J -- "能" --> K["更新映射与权限"]
    J -- "不能，私有写入" --> L["分配新页并复制内容"]
```

上图省略大页、非线性映射、并发重试和其他特殊项。对照 [`mm/memory.c:3349`](mm/memory.c#L3349) 与 [`mm/memory.c:3293`](mm/memory.c#L3293) 阅读。第一次匿名只读可能使用共享零页，首次写入再得到私有页。普通文件映射可以沿 [`mm/memory.c:3237`](mm/memory.c#L3237) → [`mm/memory.c:3084`](mm/memory.c#L3084) → [`mm/filemap.c:1595`](mm/filemap.c#L1595) 读到页缓存。

### 9.2　写时复制的两个时刻

**时刻一，创建子进程。** `copy_mm()` 发现未指定 `CLONE_VM`，沿 [`kernel/fork.c:669`](kernel/fork.c#L669) `dup_mm()` → [`kernel/fork.c:312`](kernel/fork.c#L312) `dup_mmap()` → [`mm/memory.c:847`](mm/memory.c#L847) `copy_page_range()` 跟下去。关键证据在 [`mm/memory.c:701`](mm/memory.c#L701)，对满足写时复制条件的映射，父进程的 PTE 会被写保护，给子进程使用的条目也变成只读。VMA 仍然允许逻辑上的私有写入。

**时刻二，子进程第一次修改那一页。** 当写入引发保护性缺页，[`mm/memory.c:2254`](mm/memory.c#L2254) 的 `do_wp_page()` 判断旧页能否复用。若私有页仍由父子共享，通常要分配新页、复制内容并更新写入方的映射。后续再改同一页的另一个字节，若权限已就绪，就不必为每个字节重新复制整页。

**预测。** 在父进程已写过的 128 个私有页中，子进程每页只改 1 个字节，和只读同样 128 个字节相比，会多多少轻微缺页？先写下答案，再看[实验 B](#lab-b)。用 [`arch/x86/mm/fault.c:1148`](arch/x86/mm/fault.c#L1148) 核对 `VM_FAULT_MAJOR` 对统计分类的影响。轻微缺页仍可能包括页表更新、分配和复制。

### 9.3　内存分配慢时，怎样继续追

| 层次 | 阅读路径 | 要看什么 |
|---|---|---|
| 内核小对象 | [`include/linux/slub_def.h:255`](include/linux/slub_def.h#L255) → [`mm/slub.c:1981`](mm/slub.c#L1981) 或 [`mm/slub.c:2899`](mm/slub.c#L2899) | 已知大小、动态大小和大对象可能走不同分支。空闲对象耗尽后再读 [`mm/slub.c:1790`](mm/slub.c#L1790) |
| 物理页 | [`mm/page_alloc.c:2212`](mm/page_alloc.c#L2212) → [`mm/page_alloc.c:1639`](mm/page_alloc.c#L1639) | `order` 为 n 通常请求连续的 2ⁿ 个基本页。看 zone、可用水位和分配标志 |
| 慢路径 | [`mm/page_alloc.c:2013`](mm/page_alloc.c#L2013) → [`mm/page_alloc.c:1886`](mm/page_alloc.c#L1886) → [`mm/vmscan.c:2137`](mm/vmscan.c#L2137) | 允许阻塞时，发起分配的线程可能亲自执行直接回收 |
| 后台回收 | [`mm/page_alloc.c:1959`](mm/page_alloc.c#L1959) → 另一个执行上下文 [`mm/vmscan.c:2655`](mm/vmscan.c#L2655) → [`mm/vmscan.c:2333`](mm/vmscan.c#L2333) | `kswapd` 被唤醒后试图恢复可用内存水位。它的 CPU 时间和申请线程的直接回收要分开 |

再读 [`include/linux/gfp.h:101`](include/linux/gfp.h#L101) 的 `GFP_ATOMIC` 和 `GFP_KERNEL`。这个版本用 `__GFP_WAIT` 等标志描述允许的行为。可睡眠上下文和不能阻塞的上下文对慢路径的容忍度不同。

**验收。** 画出分配者、`kswapd`、块设备三条时间线。如果只有 `kswapd` 活跃的证据，能否断言某个主线程因直接回收而卡住？还需要主线程的调用栈、回收区间或相应跟踪事件。

<a id="vfs"></a>

## 10　一次读取如何经过 VFS、页缓存与块层

### 10.1　从 fd 到文件对象

在 [`fs/open.c:991`](fs/open.c#L991) 里，`get_unused_fd_flags()` 先保留描述符编号，`do_filp_open()` 处理路径与打开过程，成功后 `fd_install()` 把文件对象装入表中。若打开失败，找出 `put_unused_fd()` 为什么必不可少。

| 对象 | 职责 | 关键关系 |
|---|---|---|
| [`include/linux/fdtable.h:44`](include/linux/fdtable.h#L44) `files_struct` | 任务能通过哪些 fd 访问文件 | `current->files` 指向它，fd 是表索引 |
| [`include/linux/fs.h:933`](include/linux/fs.h#L933) `file` | 一次打开所持有的状态 | `f_pos`、`f_flags`、`f_op`、`f_path`、`f_mapping` |
| [`include/linux/dcache.h:116`](include/linux/dcache.h#L116) `dentry` | 路径中的名字与目录层次 | 正常的已解析目录项可由 `d_inode` 找到 inode |
| [`include/linux/fs.h:735`](include/linux/fs.h#L735) `inode` | 文件元数据和操作 | 通过 `i_mapping` 联系文件内容的缓存 |
| [`include/linux/fs.h:630`](include/linux/fs.h#L630) `address_space` | 文件页缓存及其操作 | `page_tree`、`a_ops`，与进程虚拟地址空间 `mm_struct` 区分 |
| [`include/linux/fs.h:1360`](include/linux/fs.h#L1360) `super_block` | 一份文件系统实例的状态 | 追到文件系统类型与实例级操作 |

### 10.2　对照两种文件，找到调用分叉

`read()` → `vfs_read()` 之后问“当前 `file->f_op` 指向哪张表”。看 [`include/linux/fs.h:1537`](include/linux/fs.h#L1537) 和 [`fs/read_write.c:280`](fs/read_write.c#L280)，本版本的同步读也可能调用名为 `aio_read` 的回调。

| 类型 | 操作表 | `.read` | `.aio_read` | 下一步 |
|---|---|---|---|---|
| 管道读端 | [`fs/pipe.c:856`](fs/pipe.c#L856) | `do_sync_read` | `pipe_read` | 检查管道缓冲区与等待队列 |
| Ext3 普通文件 | [`fs/ext3/file.c:55`](fs/ext3/file.c#L55) | `do_sync_read` | `generic_file_aio_read` | 对普通缓冲读取，查页缓存和预读 |

进入 [`mm/filemap.c:1349`](mm/filemap.c#L1349) 和 [`mm/filemap.c:1044`](mm/filemap.c#L1044)，只跟普通缓冲读，先略过直接 I/O。缓存页已就绪时可以从页中复制。未命中时可能触发 [`mm/filemap.c:1073`](mm/filemap.c#L1073) 的同步预读，或者需要 [`mm/filemap.c:1191`](mm/filemap.c#L1191) 的 `readpage`。即使找到了页，也得检查页是否已经就绪、是否需要等待其他读者发起的 I/O。

### 10.3　从文件系统到设备，再返回等待者

1. 在 [`fs/ext3/inode.c:1740`](fs/ext3/inode.c#L1740) 找单页与多页读取。多页路径可进入 [`fs/mpage.c:359`](fs/mpage.c#L359)，结合文件系统的块映射函数准备 I/O。
2. 在 [`fs/mpage.c:73`](fs/mpage.c#L73) 看 `bio->bi_end_io = mpage_end_io`，再进入 [`block/blk-core.c:1634`](block/blk-core.c#L1634) 的 `submit_bio()`。先记录回调地址，等分析完成路径时再回头。
3. [`block/blk-core.c:1586`](block/blk-core.c#L1586) 的 `generic_make_request()` 经 [`block/blk-core.c:1465`](block/blk-core.c#L1465) 的内部函数调用队列的 `make_request_fn`。对采用请求队列的常见路径，继续读 [`block/blk-core.c:1232`](block/blk-core.c#L1232)。不同设备可能提供自己的提交方法。
4. 设备稍后报告完成。沿 [`block/blk-core.c:2323`](block/blk-core.c#L2323)、[`block/blk-core.c:2030`](block/blk-core.c#L2030)、[`fs/bio.c:1443`](fs/bio.c#L1443) 追到 `bi_end_io`。在 `mpage_end_io` 中看页面状态更新和解锁，再联系等待者唤醒。

**三个对象要分清。** [`include/linux/blk_types.h:33`](include/linux/blk_types.h#L33) 的 `bio` 描述一批块 I/O 数据，[`include/linux/blkdev.h:79`](include/linux/blkdev.h#L79) 的 `request` 表示要处理的请求，[`include/linux/blkdev.h:263`](include/linux/blkdev.h#L263) 的 `request_queue` 管理队列及其回调。预读、合并和拆分都可能改变数量，因此一次 `read()` 与一次设备请求之间没有固定的一一对应关系。

**验收。** 解释“第二次读取同一文件明显变快”的两种可能原因，例如页缓存命中或第一次读取引发的预读已完成。再写明怎样利用请求发出和完成事件区分它们。实验 A 使用管道和内存归档，不产生可用来验证 Ext3 读盘性能的工作负载。

<a id="more"></a>

## 11　网络、设备驱动与 CPU 电源管理（选读）

### 11.1　网络包到了，读 socket 的任务何时醒

先区分 [`include/linux/skbuff.h:325`](include/linux/skbuff.h#L325) 的 `sk_buff` 与 [`include/net/sock.h:238`](include/net/sock.h#L238) 的 `sock`。前者跟着包走，后者保存连接状态、队列和回调。选一个已建立的 IPv4 TCP 连接，暂时跳过握手、转发、重传与拥塞控制。

1. **收包上下文。** 在 [`net/core/dev.c:3768`](net/core/dev.c#L3768) 的 `net_rx_action()` 找 NAPI 轮询。后续交付路径因驱动、GRO 和积压队列而异，先从 [`net/core/dev.c:3237`](net/core/dev.c#L3237) 的 `netif_receive_skb()` 和 [`net/core/dev.c:3100`](net/core/dev.c#L3100) 的内部实现看协议分派。
2. **本地交付。** 从 [`net/ipv4/ip_input.c:375`](net/ipv4/ip_input.c#L375) 的 `ip_rcv()`，追本机接收的路由结果、[`net/ipv4/ip_input.c:253`](net/ipv4/ip_input.c#L253) 的 `ip_local_deliver()` 与 [`net/ipv4/tcp_ipv4.c:1617`](net/ipv4/tcp_ipv4.c#L1617) 的 `tcp_v4_rcv()`。
3. **数据就绪。** 读 [`net/ipv4/tcp_input.c:5232`](net/ipv4/tcp_input.c#L5232) 的 `tcp_rcv_established()`，搜索 `sk_data_ready`。用 [`net/core/sock.c:1904`](net/core/sock.c#L1904) 的 `sock_def_readable()` 观察一种默认唤醒方式。不同 socket 可以覆盖回调。
4. **回到读者。** 从 [`net/socket.c:709`](net/socket.c#L709) 的 `sock_recvmsg()` 追协议操作，定位 [`net/ipv4/tcp.c:1404`](net/ipv4/tcp.c#L1404) 的 `tcp_recvmsg()`。把它的等待条件与空管道对照。

练习时分开标记数据到达、进入可读队列、发出唤醒、应用切入这四个时刻。实验 A 为减少外部变量关闭了虚拟网卡，这一节用来读源码。

### 11.2　从驱动注册追到 probe

以 platform 总线为例。先在 [`include/linux/device.h:122`](include/linux/device.h#L122) 看通用 `device_driver`，再看 [`include/linux/platform_device.h`](include/linux/platform_device.h) 内嵌它的 `platform_driver`。先读注册，再读匹配，最后读探测。

| 阶段 | 入口 | 如果没走到下一步，先查什么 |
|---|---|---|
| 注册 | [`drivers/base/platform.c:437`](drivers/base/platform.c#L437) `platform_driver_register` → [`drivers/base/driver.c:222`](drivers/base/driver.c#L222) `driver_register` | 驱动是否编入、初始化函数是否执行、注册结果如何 |
| 匹配 | [`drivers/base/platform.c:627`](drivers/base/platform.c#L627) `platform_match` | 对应设备是否存在，设备树、ID 表或名称分支是否命中 |
| 探测 | [`drivers/base/dd.c:200`](drivers/base/dd.c#L200) `driver_probe_device` → [`drivers/base/dd.c:108`](drivers/base/dd.c#L108) `really_probe` → [`drivers/base/platform.c:404`](drivers/base/platform.c#L404) `platform_drv_probe` | 哪一层调用实际的 `probe`，失败时释放了什么资源 |

设备和驱动的注册顺序可以不同。用下面的命令选一个文件，把注册点、`.driver.name`、`.probe` 和 `.remove` 放在同一页笔记里。用对应目录的 Makefile 与 `.config` 另查是否编入当前镜像。

```bash
git grep -n 'platform_driver_register(' -- drivers/input/ | head
git grep -n 'platform_match' -- drivers/base/platform.c
```

### 11.3　用 CPUFreq 与 CPUIdle 分析频率和空闲状态

| 想查什么 | 从哪里开始 | 阅读目标 |
|---|---|---|
| 谁规定频率范围 | [`include/linux/cpufreq.h:85`](include/linux/cpufreq.h#L85) 的 `cpufreq_policy` | 看 `min`、`max`、`cur`、关联 CPU 与 governor |
| userspace 如何传入目标 | [`drivers/cpufreq/cpufreq.c:627`](drivers/cpufreq/cpufreq.c#L627) → [`drivers/cpufreq/cpufreq_userspace.c:72`](drivers/cpufreq/cpufreq_userspace.c#L72) | 追设置速度的回调及策略范围限制 |
| ondemand 如何根据负载选择 | [`drivers/cpufreq/cpufreq_ondemand.c:542`](drivers/cpufreq/cpufreq_ondemand.c#L542) → [`drivers/cpufreq/cpufreq_ondemand.c:406`](drivers/cpufreq/cpufreq_ondemand.c#L406) | 找采样、阈值和升降频的分支。编入此策略并不意味着它在运行 |
| 哪个驱动接收请求 | [`drivers/cpufreq/cpufreq.c:1523`](drivers/cpufreq/cpufreq.c#L1523) 与 [`drivers/cpufreq/cpufreq.c:1899`](drivers/cpufreq/cpufreq.c#L1899) | 沿 `cpufreq_driver->target` 找具体注册实现，检查返回值与转换通知 |
| 哪里可观察转换 | [`drivers/cpufreq/cpufreq.c:322`](drivers/cpufreq/cpufreq.c#L322) | 在第 359 行看 `trace_cpu_frequency` 记录的值与 CPU 编号 |
| CPU 没有任务时做什么 | [`arch/x86/kernel/process_64.c:108`](arch/x86/kernel/process_64.c#L108) → `pm_idle`，启用相应实现时读 [`drivers/cpuidle/cpuidle.c:50`](drivers/cpuidle/cpuidle.c#L50) | 跟踪 `select` 和 `enter`，再看 [`drivers/cpuidle/governors/menu.c:233`](drivers/cpuidle/governors/menu.c#L233) 的预测逻辑 |

**验收。** 假设一个应用请求提高 CPU 频率，列出从请求到任务更早完成之间需要验证的事实。至少包括请求被处理、限制实际变化、驱动实施、目标任务在相关 CPU 上执行、受影响的代码段对频率敏感。若任务在等另一个进程写入管道，先追写者。

<a id="android"></a>

## 12　怎样迁移到 Android 性能分析

本仓库可用来学 Linux 的通用机制。这里没有目标手机的厂商内核配置、Android Binder 驱动实现或 Qualcomm QPerformance 服务代码。做设备分析时，以目标内核分支、实际启用的事件和设备记录为准。不要把这份 x86_64 镜像用于手机刷机，也不要把 QEMU 的耗时当作手机基准。

### 12.1　从 Perfetto 时间线回到内核问题

拿到一段启动、滑动或点击响应记录，先选定起点、终点和关键线程 TID。再判断这一段时间主要花在哪里。表中的事件是筛选思路，具体可用性与字段以设备为准。

| 时间线现象 | 回本项目看什么 | 下一项证据 |
|---|---|---|
| 主线程较长时间处于 Running | `update_curr()`、`scheduler_tick()`、中断路径 | 采样栈或函数区间，查看同 CPU 上的 IRQ 和频率 |
| Runnable 等了很久才 Running | `try_to_wake_up()`、`pick_next_task()`、`select_task_rq_fair()` | 谁占用了允许的 CPU，是否迁移，组调度、优先级和亲和性如何 |
| Sleeping 后被另一个线程唤醒 | `pipe_wait()`、`futex_wait()`、`hrtimer_wakeup()` | 追唤醒者及其前置工作。若是 Binder 请求，另查目标设备上的事务和服务端线程 |
| 不可中断等待 | `do_generic_file_read()`、回收路径、锁等待点 | 匹配阻塞位置、块请求、回收与完成事件，单凭 D 状态不足以定位 I/O |
| 新进程一启动就出现缺页峰值 | `copy_page_range()`、`do_wp_page()`、`filemap_fault()` | 对比轻微与主要缺页、匿名页写入、文件缓存冷热和实际读盘 |
| 性能锁已请求但响应仍慢 | `cpufreq_policy`、`__cpufreq_driver_target()` | 在厂商代码中查资源 ID、值、持续时间、合并和释放，再对齐生效区间与任务执行 |

对于“线程被切出时仍为 R”的片段，任务可能一直具备运行资格。此时用上次切出到下次切入估计等待区间，无需强行寻找新的唤醒事件。如果同一窗口内任务反复睡眠、迁移或存在丢事件，先逐段配对，缺失区间标为未知。

### 12.2　把性能锁和调度问题拆开验证

如果在另一个仓库读到 `perfmodule_submit_request` 一类请求入口，可以用下面的顺序做笔记。

1. **请求。** 谁提交、请求了什么资源、持续多久、如何识别这一次请求？
2. **策略。** 是否与已有请求合并，是否被上限、设备状态或其他策略限制？找真实生效值。
3. **执行。** 请求最终落到哪个驱动或节点？频率变化与任务运行的 CPU 是否能对应起来？
4. **结果。** 关键时间段缩短了吗？分开比较执行时间、可运行等待时间和阻塞时间。若服务端处于关键路径，也要对服务端做同样的分解。

**示例推理。** 第 2 章中读者从切出到切入约 19.789 ms。假设其余事件时刻不变，即使将唤醒到切入的 0.127 ms 完全消除，这段时间也只缩短约 0.64%。想寻找更大的收益，应先追查写者为何到那时才写入。在真实应用中，写者也可能受 CPU 速度影响，所以这个估算只描述“只优化读者唤醒之后”这一假设。

### 12.3　复用统计方法

[`fs/proc/base.c:408`](fs/proc/base.c#L408) 表明本版本 `/proc/<pid>/schedstat` 依次输出以下内容。

| 列 | 字段 | 含义 |
|---|---|---|
| 1 | `se.sum_exec_runtime` | 累计执行时间，单位为纳秒 |
| 2 | `sched_info.run_delay` | 累计可运行等待时间，单位为纳秒 |
| 3 | `sched_info.pcount` | 调度到 CPU 的累计次数 |

读 [`kernel/sched_stats.h:183`](kernel/sched_stats.h#L183) 和 [`kernel/sched_stats.h:202`](kernel/sched_stats.h#L202)，看时间戳如何记录、何时累计。对同一存活任务取两次样本，分别计算差值。若 `Δpcount > 0`，`Δrun_delay / Δpcount` 可以粗看该窗口每次调入对应的等待量。边界处跨窗口的等待、迁移和计数更新时机会影响估算，长尾要回到逐次事件。实验 A 打印的是 **PID 1** 的累计统计，不能拿它替代子进程的 B 到 C。

[返回目录](#toc) · [接下来准备构建与实验环境](#build)

<a id="build"></a>

## 13　CLion、clangd、独立构建与符号定位

### 13.1　先确认现成文件

```bash
pwd
ls -lh .config compile_commands.json include/generated/autoconf.h \
    System.map vmlinux arch/x86/boot/bzImage
file vmlinux arch/x86/boot/bzImage
grep UTS_RELEASE include/generated/utsrelease.h
grep LINUX_COMPILER include/generated/compile.h
uname -r
```

最后一条显示宿主机当前运行的内核。要验证实验版本，看虚拟机打印的 `GUEST 2.6.39.4`。工作区已有 `bzImage` 时，可直接跳到[第 14 章](#lab-a)。若缺少文件，先完成 13.3 节。

| 文件 | 用途 |
|---|---|
| `.config`、`include/generated/autoconf.h` | 构建选项和生成的预处理宏 |
| `compile_commands.json` | 按编译单元记录工作目录、宏、头文件路径和编译参数 |
| `vmlinux`、`System.map` | ELF 内核与符号地址，用于反汇编、符号定位 |
| `arch/x86/boot/bzImage` | 交给 QEMU 的可启动 x86 镜像 |

### 13.2　用已有编译数据库阅读

当前工作区的数据库有 **1,792 条记录**，对应 1,792 个不同文件，记录中的源文件路径均能在本地解析。`init/main.c`、`kernel/sched.c`、`kernel/fork.c`、`mm/memory.c` 和 `fs/read_write.c` 都有独立命令。

在 CLion 中把根目录的 `compile_commands.json` 作为编译数据库项目打开，源文件根目录选本仓库。若 IDE 已导入该项目，可直接定位 `kernel/sched.c`。可以依次测试从 `schedule()` 到 `pick_next_task()`，从 `fair_sched_class` 到 `pick_next_task_fair()`，从 `p->se` 到 `struct sched_entity`。编辑器版本不同，界面名称可能不同。

**为什么找不到 `kernel/sched_fair.c` 的独立条目？** [`kernel/Makefile:5`](kernel/Makefile#L5) 构建 `sched.o`。[`kernel/sched.c:1993`](kernel/sched.c#L1993) 用 `#include "sched_fair.c"` 把它并入同一个编译单元。优先从 `sched.c` 的包含点或回调表跳入，单独检查 `sched_fair.c` 可能缺少上文定义。另一个例子是 `fs/ext4/file.c`，本次因配置未启用 Ext4 而缺少命令。这两种原因要分开诊断。

下面的检查针对当前使用 `arguments` 数组的数据库。换目录后若出现大量无效路径，应在目标目录重新生成数据库。

```bash
python3 - <<'PY'
import json, pathlib
P = pathlib.Path
db = json.loads(P("compile_commands.json").read_text())
files = {(P(x["directory"]) / x["file"]).resolve() for x in db}
print("entries", len(db), "unique", len(files), "exist", sum(p.is_file() for p in files))
for s in ("kernel/sched.c", "kernel/sched_fair.c", "mm/memory.c", "fs/ext4/file.c"):
    print(s, P(s).resolve() in files)
PY
```

本机 clangd 14 检查 `kernel/sched.c` 时能加载数据库，但报告不认识 `-maccumulate-outgoing-args` 和 `-fconserve-stack`。下面生成一份临时副本仅供 clangd 使用，保留原数据库和实际 GCC 编译参数。

```bash
INDEX=$(mktemp -d /tmp/linux2639-index.XXXXXXXX)
python3 - "$INDEX" <<'PY'
import json, pathlib, sys
db = json.loads(pathlib.Path("compile_commands.json").read_text())
for item in db:
    item["arguments"] = [a for a in item["arguments"]
                         if a not in {"-maccumulate-outgoing-args", "-fconserve-stack"}]
(pathlib.Path(sys.argv[1]) / "compile_commands.json").write_text(json.dumps(db))
PY
clangd --check=kernel/sched.c --compile-commands-dir="$INDEX" > "$INDEX/check.log" 2>&1
grep -E '^E\[|All checks' "$INDEX/check.log" | head
```

本次检查得到 `All checks completed, 0 errors`，只覆盖 `kernel/sched.c` 这个编译单元。若独立 clangd 客户端需要长期使用，可在项目的 `.clangd` 配置中合并以下规则。已有配置时不要覆盖整个文件。该规则只影响读取它的 clangd 客户端。

```yaml
CompileFlags:
  Remove: [-maccumulate-outgoing-args, -fconserve-stack]
```

### 13.3　用独立源码副本编译

本仓库根目录已有原地构建的文件。为保留现有配置、镜像及索引，在临时目录解出已提交的源码，在那里构建。`git archive HEAD` 不包含未提交改动，当前 `.config` 另行复制。若正在验证自己尚未提交的源码修改，记得将改动带入实验副本。

本次环境为 Linux x86_64，使用 GCC 11.4、GNU Make、binutils 和 Git。完整构建可能产生旧代码相关的警告，判断成败看退出状态与最终产物。

```bash
SRC=$PWD
WORK=$(mktemp -d /tmp/linux2639-build.XXXXXXXX)
echo "WORK=$WORK"
(
    set -eo pipefail
    git archive HEAD | tar -x -C "$WORK"
    cd "$WORK"
    if test -f "$SRC/.config"; then
        cp "$SRC/.config" .config
        make ARCH=x86_64 CC=gcc-11 oldconfig
    else
        make ARCH=x86_64 CC=gcc-11 x86_64_defconfig
    fi
    make -j6 ARCH=x86_64 CC=gcc-11 bzImage > build.log 2>&1
    tail -n 8 build.log
    file arch/x86/boot/bzImage
)
```

在本次独立构建中出现 `Kernel: arch/x86/boot/bzImage is ready`，新镜像也跑通了实验 A。另行生成的 `x86_64_defconfig` 与本机 `.config` 的配置项一致。若构建失败，先读 `grep -nE 'error:|undefined reference|No rule to make' "$WORK/build.log" | head`。原有编译笔记涉及清理与安装。做本指南的实验时，不需要在原目录执行 `make mrproper`、`make install` 或更改宿主机的启动项。

**按需读单个编译单元。** 这些命令在副本中执行。

```bash
(
    cd "$WORK" || exit 1
    make -j4 ARCH=x86_64 CC=gcc-11 kernel/sched.i fs/read_write.i
    rg -n 'pick_next_task_fair\(' kernel/sched.i | head
    rg -n 'sys_read\(' fs/read_write.i | head
)
```

若需重新采集编译命令，可以在**新的实验副本**完成配置后，把上面的首次 `make ... bzImage` 替换为 `bear -- make -j6 ARCH=x86_64 CC=gcc-11 bzImage`。Bear 只能采集实际发生的编译，增量构建可能只得到很少的条目。新数据库指向构建副本，配合该副本打开，删除副本后相应路径会失效。

### 13.4　没有源码调试信息时也能查符号

```bash
grep -E ' (start_kernel|schedule|try_to_wake_up|do_wp_page|sys_read)$' System.map
gdb -q -batch -ex 'info address schedule' -ex 'info address do_wp_page' vmlinux
objdump -d --disassemble=schedule vmlinux | head -n 30
```

当前 `vmlinux` 保留符号，GDB 可以找到上述地址，但会提示缺少调试信息。需要按源码行调试时，可在独立副本中执行 `scripts/config --enable DEBUG_INFO`，再运行 `make ARCH=x86_64 CC=gcc-11 oldconfig` 和 `make -j6 ARCH=x86_64 CC=gcc-11 bzImage`。用同一构建生成的 `vmlinux` 和镜像配对，避免地址错位。优化及内联仍可能令某些局部变量不可见。

<a id="lab-a"></a>

## 14　实验 A　在 QEMU 中追踪管道唤醒

**实验目标**　 在当前内核上获得 `sched_wakeup_new`、`sched_switch`、`sched_wakeup`，独立复算第 2 章的两个区间。无需安装内核、修改宿主机追踪配置或准备磁盘镜像。

### 14.1　实验条件和工作目录

- 在 Linux x86_64 主机上准备 `gcc`、`python3`、系统调用号头文件 `asm/unistd.h`、`qemu-system-x86_64`、`timeout`、`grep`、`sed`、`awk`。打包工具使用本项目的 [`usr/gen_init_cpio.c`](usr/gen_init_cpio.c) 现场编译。
- 当前工作区已构建时留在仓库根目录。若要用 13.3 节的新镜像，先运行 `cd "$WORK"`。接下来在同一个终端按顺序运行，保留 `LAB` 变量。若换了终端，可用脚本开头输出的 `LAB=...` 恢复路径。临时目录路径不含空格。
- 本地静态 BusyBox 在这个内核上实际报过 `FATAL: kernel too old`。下方用一个不链接 libc 的最小 x86-64 用户程序做 PID 1，直接使用系统调用。初读可以略过汇编，只关注 `_start()` 中的顺序。
- 归档提供 `/dev/console`。程序在客户机中将 debugfs 挂到 `/debug`，因此本实验路径为 `/debug/tracing`。所有追踪开关仅在虚拟机中生效。

```bash
command -v gcc qemu-system-x86_64 timeout grep sed awk
test -s arch/x86/boot/bzImage && file arch/x86/boot/bzImage
test -f usr/gen_init_cpio.c && echo 'cpio source OK'
```

### 14.2　复制整个代码块运行

脚本创建一个临时目录，生成 `init.c` 和可重复使用的 `run.sh`。程序设置的系统调用封装仅供此例使用，第 4、5 个参数固定为零。不要在宿主机上手工运行生成的 `init`。虚拟机用软件模拟、1 个 vCPU、512 MiB 内存，不挂宿主磁盘，关闭虚拟网卡。

```bash
LAB=$(mktemp -d /tmp/linux2639-lab.XXXXXXXX)
echo "LAB=$LAB"
cat > "$LAB/init.c" <<'C'
#include <asm/unistd.h>

/* x86-64 Linux. All calls below take at most three nonzero arguments. */
static long call(long nr, long a, long b, long c)
{
    long ret;
    __asm__ volatile("xor %%r10d,%%r10d\n\t"
                     "xor %%r8d,%%r8d\n\t"
                     "syscall"
                     : "=a"(ret) : "a"(nr), "D"(a), "S"(b), "d"(c)
                     : "rcx","r11","r10","r8","cc","memory");
    return ret;
}
#define S(n,a,b,c) call(__NR_##n,(long)(a),(long)(b),(long)(c))
#define SAY(s) S(write,1,s,sizeof(s)-1)
#define T "/debug/tracing/"

static void stop(void) __attribute__((noreturn));
static void stop(void)
{
    for (;;) S(pause,0,0,0);
}

static void check(long r, const char *what)
{
    if (r >= 0) return;
    int i = 0;
    while (what[i]) ++i;
    SAY("FAILED ");
    S(write,1,what,i);
    SAY("\n");
    stop();
}

static void set(const char *path, const char *v)
{
    long fd = S(open,path,1,0);   /* O_WRONLY */
    check(fd,path);
    if (S(write,fd,v,1) != 1) check(-1,path);
    S(close,fd,0,0);
}

static void show(const char *path)
{
    static char buf[4096];
    long n, fd = S(open,path,0,0);
    check(fd,path);
    while ((n = S(read,fd,buf,sizeof(buf))) > 0)
        S(write,1,buf,n);
    check(n,path);
    S(close,fd,0,0);
}

__attribute__((force_align_arg_pointer,noreturn)) void _start(void)
{
    int p[2], status = -1;
    long delay[2] = {0, 20000000};  /* 20 ms */
    char byte;
    if (S(getpid,0,0,0) != 1) S(exit,1,0,0);
    check(S(mount,"proc","/proc","proc"),"proc");
    check(S(mount,"debugfs","/debug","debugfs"),"debugfs");
    SAY("GUEST ");
    show("/proc/sys/kernel/osrelease");
    check(S(pipe,p,0,0),"pipe");
    set(T "tracing_on","0");
    set(T "events/sched/sched_switch/enable","1");
    set(T "events/sched/sched_wakeup/enable","1");
    set(T "events/sched/sched_wakeup_new/enable","1");
    set(T "tracing_on","1");
    long pid = S(fork,0,0,0);
    check(pid,"fork");
    if (!pid) {
        S(prctl,15,"reader",0);    /* PR_SET_NAME */
        S(close,p[1],0,0);
        long n = S(read,p[0],&byte,1);
        S(exit,n == 1 && byte == 'x' ? 0 : 1,0,0);
    }
    S(close,p[0],0,0);
    check(S(nanosleep,delay,0,0),"nanosleep");
    check(S(write,p[1],"x",1),"pipe write");
    S(close,p[1],0,0);
    check(S(wait4,pid,&status,0),"wait4");
    set(T "tracing_on","0");
    if (status != 0) check(-1,"child");
    SAY("PIPE OK\n");
    show(T "trace");
    SAY("PID1 schedstat ");
    show("/proc/self/schedstat");
    SAY("END LAB\n");
    stop();
}
C
cat > "$LAB/run.sh" <<'RUN'
set -eu
LAB=$(dirname "$0")
gcc -m64 -Os -static -nostdlib -fno-stack-protector -fno-pie -no-pie \
    "$1" -o "$LAB/init"
gcc -O2 usr/gen_init_cpio.c -o "$LAB/gen_init_cpio"
cat > "$LAB/list" <<EOF
dir /dev 0755 0 0
nod /dev/console 0600 0 0 c 5 1
dir /proc 0755 0 0
dir /debug 0755 0 0
file /init $LAB/init 0755 0 0
EOF
"$LAB/gen_init_cpio" "$LAB/list" > "$LAB/root.cpio"
timeout 12s qemu-system-x86_64 -accel tcg -m 512M -smp 1 \
    -kernel arch/x86/boot/bzImage -initrd "$LAB/root.cpio" \
    -append 'console=ttyS0 rdinit=/init quiet panic=1' \
    -display none -monitor none -serial stdio -nic none -no-reboot \
    > "$LAB/serial.log" 2>&1 || test "$?" -eq 124
grep -aE 'GUEST|PIPE OK|reader|schedstat|COW|BEFORE |AFTER |END LAB|FAILED|panic' "$LAB/serial.log" || true
grep -aq 'END LAB' "$LAB/serial.log"
RUN
bash "$LAB/run.sh" "$LAB/init.c"
```

**通过标准。** 输出包括 `GUEST 2.6.39.4`、`PIPE OK`、含 `reader` 的事件行和 `END LAB`。串口完整输出在 `"$LAB/serial.log"`。PID 1 打印结束标记后会停在 `pause`，外层 `timeout` 约 12 秒后结束 QEMU，所以看到超时终止消息是预期行为。脚本还会检查结束标记。机器较慢时可在临时 `run.sh` 把 `12s` 调长。

### 14.3　按任务 ID 对齐事件

```bash
cp "$LAB/serial.log" "$LAB/pipe.log"
grep -aE 'sched_wakeup_new: comm=init |prev_comm=reader |sched_wakeup: comm=reader |next_comm=reader ' "$LAB/pipe.log"
```

先找 `prev_comm=reader` 且 `prev_state=S` 的切出，再找同一个 PID 的 `sched_wakeup` 且 `success=1`，最后找紧随其后的同 PID 切入。`prev_state=x` 是退出附近的状态，别把它选为开始。可对照 [`include/trace/events/sched.h:55`](include/trace/events/sched.h#L55)、[`include/trace/events/sched.h:113`](include/trace/events/sched.h#L113) 的字段定义。

下面的脚本只解析本实验的单 CPU 事件格式，按出现顺序配对。它不依赖特定 PID。多线程、更长的系统记录需要另外处理丢事件、重复唤醒和 PID 复用。

```bash
cat > "$LAB/measure.py" <<'PY'
from decimal import Decimal
import re, sys
a = b = tid = None
with open(sys.argv[1], errors="replace") as f:
    for line in f:
        m = re.search(r"\[(\d+)\]\s+(\d+\.\d+): (sched_\w+): (.*)", line)
        if not m:
            continue
        cpu, stamp, event, fields = m.groups()
        t = Decimal(stamp)
        v = dict(re.findall(r"(\w+)=([^\s]+)", fields))
        if (event == "sched_switch" and v.get("prev_comm") == "reader"
                and v.get("prev_state") == "S"):
            a, b, tid = t, None, v["prev_pid"]
        elif (a is not None and b is None and event == "sched_wakeup"
              and v.get("pid") == tid and v.get("success") == "1"):
            b = t
        elif b is not None and event == "sched_switch" and v.get("next_pid") == tid:
            print("TID", tid, "A", a, "B", b, "C", t)
            print("A-B sleep (ms)", (b-a)*1000, "B-C wake to switch (us)", (t-b)*1000000)
            break
    else:
        raise SystemExit("No complete reader sequence. Inspect the serial log.")
PY
python3 "$LAB/measure.py" "$LAB/pipe.log"
```

### 14.4　只改变一个变量

将父进程睡眠请求改为 50 ms，其余实验逻辑保持不变。脚本每次覆盖 `serial.log`，所以比较前先保存第一轮的 `pipe.log`。

```bash
sed 's/20000000/50000000/;s/20 ms/50 ms/' "$LAB/init.c" > "$LAB/slow.c"
bash "$LAB/run.sh" "$LAB/slow.c"
python3 "$LAB/measure.py" "$LAB/serial.log"
```

| 一次实测 | A 切出（秒） | B 唤醒（秒） | C 切入（秒） | A 到 B | B 到 C |
|---|---:|---:|---:|---:|---:|
| 父进程请求睡 20 ms | 1.129988 | 1.149650 | 1.149777 | 19.662 ms | 127 µs |
| 父进程请求睡 50 ms | 1.125712 | 1.175727 | 1.175860 | 50.015 ms | 133 µs |

本次变化主要发生在等写者的区间。两次的 B 到 C 只差 6 µs，单次样本不足以证明调度延迟存在稳定差异。若做报告，建议每组至少跑 5 次，保留每次结果，比较中位数并说明异常样本。TCG 模拟、宿主负载、串口输出和跟踪开销都会影响数字。

<a id="lab-b"></a>

## 15　实验 B　用只读对照验证写时复制

**实验目标**　 父进程在 `fork()` 前写好 128 个 4 KiB 对齐的页。子进程先读取自己的缺页统计，再逐页写入一个字节，最后重新读取统计。父进程在子进程退出后检查每页首字节是否仍为 1。再做一组只读对照，估计观测代码本身引起的缺页。

### 15.1　先做写入组

本实验复用实验 A 的编译、打包和引导逻辑。先运行 14.2 节，确保仍在原目录，并保留同一个 `LAB`。下面的 `sed` 保留 `init.c` 开头的系统调用和输出函数，替换从 `_start` 开始的测试逻辑。

```bash
sed '/^__attribute__((force_align_arg_pointer/,$d' "$LAB/init.c" > "$LAB/cow.c"
cat >> "$LAB/cow.c" <<'C'
static volatile unsigned char pages[128][4096] __attribute__((aligned(4096)));

__attribute__((force_align_arg_pointer,noreturn)) void _start(void)
{
    int status = -1;
    if (S(getpid,0,0,0) != 1) S(exit,1,0,0);
    check(S(mount,"proc","/proc","proc"),"proc");
    for (int i = 0; i < 128; ++i) pages[i][0] = 1;
    long pid = S(fork,0,0,0);
    check(pid,"fork");
    if (!pid) {
        SAY("BEFORE ");
        show("/proc/self/stat");
        for (int i = 0; i < 128; ++i) pages[i][0] = 2;
        SAY("AFTER ");
        show("/proc/self/stat");
        S(exit,0,0,0);
    }
    check(S(wait4,pid,&status,0),"wait4");
    if (status != 0) check(-1,"child");
    for (int i = 0; i < 128; ++i)
        if (pages[i][0] != 1) check(-1,"parent pages");
    SAY("COW parent unchanged\nEND LAB\n");
    stop();
}
C
bash "$LAB/run.sh" "$LAB/cow.c"
LC_ALL=C awk '/^(BEFORE|AFTER) / {print $1, "minflt", $11, "majflt", $13}' "$LAB/serial.log"
```

### 15.2　再做只读组

```bash
cp "$LAB/serial.log" "$LAB/cow.log"
sed 's/pages\[i\]\[0\] = 2;/(void)pages[i][0];/' "$LAB/cow.c" > "$LAB/readonly.c"
bash "$LAB/run.sh" "$LAB/readonly.c"
LC_ALL=C awk '/^(BEFORE|AFTER) / {print $1, "minflt", $11, "majflt", $13}' "$LAB/serial.log"
```

### 15.3　解释结果

本次机器上的一组结果如下。

| 子进程行为 | 开始 minflt | 结束 minflt | 轻微缺页增量 | 主要缺页增量 |
|---|---:|---:|---:|---:|
| 每页写一个字节 | 3 | 132 | 129 | 0 |
| 每页只读一个字节 | 3 | 4 | 1 | 0 |

写入组多出 `129 − 1 = 128` 次轻微缺页，与触碰的页数相符。`COW parent unchanged` 说明父进程观察到的 128 个首字节都保持原值。两条证据结合第 9 章的写保护路径，支持私有映射写时复制的解释。计数器记录整个进程的缺页，不单独标记 COW，因此不能仅凭 129 就说复制了 129 页，也不能只靠这份日志定位对照组那一次缺页的来源。

看 [`fs/proc/array.c:477`](fs/proc/array.c#L477) 和 [`fs/proc/array.c:479`](fs/proc/array.c#L479)。`/proc/self/stat` 的第 10、12 字段分别是 `minflt`、`majflt`。打印行前加了 `BEFORE` 或 `AFTER`，所以 awk 用第 11、13 列。本程序的任务名固定为 `(init)`，若进程名含空格，通用解析器需要先处理括号内的完整名称。

**扩展练习。** 保留父进程预写 128 页不动，只让子进程写前 32 页，预测扣除对照组后缺页差值的数量级。再让它对已写过的同一批页写第二遍，比较第二遍是否出现同样规模的缺页。每次只变一个因素。

[返回目录](#toc) · [接下来检查学习成果](#check)

<a id="check"></a>

## 16　排错、结课任务与笔记模板

### 16.1　遇到问题时从哪个证据开始

| 现象 | 优先检查 | 处理方法 |
|---|---|---|
| 编辑器跳到不相关架构的实现 | 编译数据库的 `directory`、架构头文件路径和 `.config` | 先验证 `kernel/sched.c` 的命令，再看是否经 `#include` 并入其他文件 |
| clangd 报两个未知参数 | 第 13 章的 `check.log` | 仅在索引配置中去掉对应参数，保留实际编译参数 |
| 缺失 `compiler-gcc*.h` 或出现 PIE 相关错误 | `gcc-11 --version`、[`Makefile:361`](Makefile#L361)、构建日志首个错误 | 使用当前仓库的 GCC 11 兼容版本和独立副本，别把其他编译器版本号随意映射过去 |
| 虚拟机里出现 `FATAL: kernel too old` | 早期用户程序使用的 libc 及内核要求 | 用实验 A 的最小程序，避免直接打包本机的 BusyBox |
| 找不到初始控制台或没有用户输出 | `cat "$LAB/list"`、`file "$LAB/init"`、`cat "$LAB/serial.log"` | 确认 `/dev/console`、`/init` 的执行位、`rdinit=/init` 和 `console=ttyS0` |
| 只看到启动信息，未见 `END LAB` | 完整串口日志中的 `FAILED`、`panic`、超时信息 | 检查镜像与配置，确认路径匹配，必要时延长超时。没有结束标记时不要记作成功 |
| 日志写着 `tracer: nop` 却有调度事件 | [`Documentation/trace/events.txt`](Documentation/trace/events.txt) | 事件开关和函数跟踪器可以独立使用，按实际出现的事件判断 |
| 能看到子进程但配不出 A、B、C | 是否在读者进入阻塞前已经有数据，是否取错 PID | 检查 `pipe.log`，改用 50 ms 的父进程延迟，再观察是否有 `prev_state=S` |
| 读到的内核版本和预期不同 | 宿主 `uname -r`、镜像 `file` 输出、客体 `GUEST` 行 | 分开标注三处来源，替换工作目录后再次确认镜像路径 |
| 只读组也出现少量轻微缺页 | 统计和输出代码本身也访问内存 | 用同一配置和相同输出路径做对照，记录原始计数和组间差值 |

### 16.2　用一页报告完成结课

从这三道题任选一道。结论可以是证据不足，但必须指出缺少哪项观测。

1. **调度。** 写者的睡眠请求从 20 ms 变为 50 ms 后，读者的延迟增加由哪个区间贡献？附至少两组原始事件，标出目标 PID、A、B、C 和时间单位。
2. **内存。** 同一子进程写入 32、64、128 个已预写的私有页，扣除只读组后，缺页量是否随页数近似线性变化？解释为何主要缺页可能始终为 0。
3. **跨系统。** 选一次 Android 响应慢的问题，记录起止时间、关键线程和一个依赖线程。把最长的一段映射到这里的具体机制，写出需要在目标设备源码中重新确认的两个差异。

### 16.3　可复制的 Markdown 笔记模板

```markdown
### 问题与场景

- 我想解释的现象　________
- 内核提交、架构、配置、实验变量　________
- 目标任务、观察窗口、时间单位　________
- 我预测会出现的结果　________

### 源码路径

| 文件和函数 | 执行者与上下文 | 进入条件 | 改变的字段或资源 | 下一步 |
|---|---|---|---|---|
|  |  |  |  |  |

### 证据与结论

- 原始事件或计数器　________
- 计算过程与对照组　________
- 支持哪个解释，理由是什么　________
- 仍然可能的其他解释　________
- 哪个观察结果会推翻我的判断　________
- 下一次只改哪个变量　________
```

### 16.4　闭卷自测

- [ ] 能在 5 分钟内从 `read` 的系统调用宏找到 `pipe_read`，并指出两处函数指针分派。
- [ ] 能解释为什么 `TASK_RUNNING` 不足以证明任务正在 CPU 上执行。
- [ ] 能说明 `se.on_rq`、`cfs_rq->curr` 和红黑树节点成员关系的区别。
- [ ] 能用两个使用不同 nice 值的任务手算虚拟运行时间增量。
- [ ] 能沿一次唤醒分别指出发起者、目标任务、目标队列、首次切入和可能的迁移。
- [ ] 能说明 PID 1、启动任务和 `kthreadd` 的关系，解释最小归档为什么包含 `/dev/console`。
- [ ] 能说明普通 `fork()` 之后描述符表、打开文件对象、VMA 和物理页各自的共享关系。
- [ ] 能从页错误的地址、VMA 和 PTE 判断下一步应该看哪个函数。
- [ ] 能说明直接回收、后台回收、页缓存未命中分别需要哪些证据。
- [ ] 能用一组对照数据解释一个性能问题，并给出尚不能得出的结论。

<a id="refs"></a>

## 17　项目内阅读材料

这些材料随项目一起提供，适合与对应实现交叉阅读。若设计文档省略了优化和特殊分支，以当前提交、配置和运行证据为准。

| 主题 | 读物 | 读完回到哪个问题 |
|---|---|---|
| 入门 | [`Documentation/zh_CN/HOWTO`](Documentation/zh_CN/HOWTO)、[`Documentation/zh_CN/CodingStyle`](Documentation/zh_CN/CodingStyle) | 怎样读已有代码、识别内核常用写法 |
| 构建 | [`Documentation/kbuild/makefiles.txt`](Documentation/kbuild/makefiles.txt)、[`Documentation/kbuild/kconfig-language.txt`](Documentation/kbuild/kconfig-language.txt) | 为什么某个文件在目录里却没参与编译 |
| 启动 | [`Documentation/filesystems/ramfs-rootfs-initramfs.txt`](Documentation/filesystems/ramfs-rootfs-initramfs.txt) | 为什么一份 cpio 归档就能提供第一个程序 |
| 公平调度 | [`Documentation/scheduler/sched-design-CFS.txt`](Documentation/scheduler/sched-design-CFS.txt)、[`Documentation/scheduler/sched-nice-design.txt`](Documentation/scheduler/sched-nice-design.txt)、[`Documentation/rbtree.txt`](Documentation/rbtree.txt) | 权重、虚拟时间和树的最左节点如何配合 |
| 多核与统计 | [`Documentation/scheduler/sched-domains.txt`](Documentation/scheduler/sched-domains.txt)、[`Documentation/scheduler/sched-stats.txt`](Documentation/scheduler/sched-stats.txt) | 哪些 CPU 之间做均衡，统计字段怎样解释 |
| 同步 | [`Documentation/DocBook/kernel-locking.tmpl`](Documentation/DocBook/kernel-locking.tmpl)、[`Documentation/RCU/whatisRCU.txt`](Documentation/RCU/whatisRCU.txt)、[`Documentation/memory-barriers.txt`](Documentation/memory-barriers.txt) | 共享状态靠什么保证可见性和生命周期 |
| 延迟执行 | [`Documentation/workqueue.txt`](Documentation/workqueue.txt)、[`Documentation/timers/timers-howto.txt`](Documentation/timers/timers-howto.txt) | 应把哪些任务推迟到可睡眠的上下文 |
| 内存 | [`Documentation/vm/active_mm.txt`](Documentation/vm/active_mm.txt)、[`Documentation/vm/slub.txt`](Documentation/vm/slub.txt)、[`Documentation/vm/locking`](Documentation/vm/locking) | 借用地址空间、小对象分配、地址空间锁分别解决什么问题 |
| 文件与块设备 | [`Documentation/filesystems/vfs.txt`](Documentation/filesystems/vfs.txt)、[`Documentation/block/biodoc.txt`](Documentation/block/biodoc.txt)、[`include/trace/events/block.h`](include/trace/events/block.h) | 读请求如何下发，怎样观察它的生命周期 |
| 驱动与电源 | [`Documentation/driver-model/platform.txt`](Documentation/driver-model/platform.txt)、[`Documentation/cpu-freq/core.txt`](Documentation/cpu-freq/core.txt)、[`Documentation/cpu-freq/governors.txt`](Documentation/cpu-freq/governors.txt) | 驱动和策略分别对哪些步骤负责 |
| 追踪 | [`Documentation/trace/events.txt`](Documentation/trace/events.txt)、[`Documentation/trace/ftrace.txt`](Documentation/trace/ftrace.txt)、[`Documentation/trace/events-power.txt`](Documentation/trace/events-power.txt)、[`include/trace/events/sched.h`](include/trace/events/sched.h) | 事件在哪里发出，字段如何对到任务与时间 |

完成第一轮后，重新打开 [`fs/pipe.c:90`](fs/pipe.c#L90)。如果能把其中五个动作与等待队列、运行队列、锁、调度事件和用户可见延迟一一对应，就可以换一条实际遇到的慢路径，用同样的方法继续读。

[返回目录](#toc) · [回到第一小时](#start)
