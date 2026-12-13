# 12 - 从零开始构建 Linux 应用世界

- **课程**：南京大学《操作系统原理》2026 春季学期
- **讲师**：蒋炎岩 (jyy)
- **课程主页**：[https://jyywiki.cn/OS/2026/](https://jyywiki.cn/OS/2026/)
- **官方讲义**：[https://jyywiki.cn/OS/2026/lect12.md](https://jyywiki.cn/OS/2026/lect12.md)
- **原视频**：[https://www.bilibili.com/video/BV17JDWBsEMi/](https://www.bilibili.com/video/BV17JDWBsEMi/)
- **版权声明**：CC BY-NC 4.0，署名归南京大学蒋炎岩

## 目录

1. [一、阶段小结：从链接加载到应用视角的操作系统](#_2)
2. [二、见证历史：从 UNIX 到 Linux](#unix-linux)
3. [三、创造世界：从 `initramfs` 开始点亮 Linux](#initramfs-linux)
4. [四、应用生态：从工具集、包管理到 AI 时代](#ai)
5. [附：官方参考与延伸阅读](#_4)

## 一、阶段小结：从链接加载到应用视角的操作系统

*(参考时间: 00:00:00)*

不知不觉，课程已经来到了 **虚拟化（Virtualization）** 部分的最后一讲。前几次课几乎每一节都在现场调试代码，每一次都引入了新的工具和底层知识；因此这节“Hacking Day”既是一次阶段性回顾，也带大家把视角拉高——看看操作系统之上完整的**应用生态**究竟是如何从零构建起来的。

### 1.1 链接、加载与 `execve` 的本质

在进入新故事之前，先回顾过去几讲的内容。虚拟化部分从程序与进程讲起：

- **进程的地址空间**：甚至还用“游戏修改器”直观体会过内存布局；
- **文件描述符与操作系统对象**：通过 `pstree`、`sperf` 等实验，理解程序如何打开并操作内核中的各种对象；
- **C 标准库的实现**：顺着层级剥开，看到标准库是如何一层层构建在底层能力之上的；
- **链接与加载**：合上了虚拟化部分的最后一块拼图。

其实回顾整个前半学期，我们一直在讨论同一个核心主题——**系统调用（syscall）的行为**，即操作系统为应用程序提供的各类 API。上一讲看似讲的是“链接与加载”，本质上讲的正是 `execve` 系统调用的行为。

当一个程序执行一条指令时，每条指令都有确定的语义；如果它发起 `execve(path, argv, envp)`，其行为就是把 `path` 对应的可执行文件所描述的**初始状态**搬进当前进程的地址空间：

- **寄存器与初始栈**：无论 x86 还是 ARM 体系结构，都会设置好栈指针寄存器 `SP`（Stack Pointer），并在初始进程栈上准备好 `argc`、`argv`、`envp` 以及辅助向量（Auxiliary Vector, `auxv`）。查看 Linux 内核加载器的源码就会发现，这些项全是一行行代码写入内存的，没有任何“魔法”。
- **ELF 段与解释器映射**：对于静态链接的程序，`execve` 读取 ELF 文件中通过 `readelf` 可见的各个 `PT_LOAD` 段，将代码段、数据段以及未初始化数据（`.bss`）加载到进程地址空间；而对于动态链接的 `a.out`，除了 `a.out` 自身的 `PT_LOAD` 等段外，内核还会一并加载 `PT_INTERP` 指定的解释器（如 `ld-linux.so`）。
- **延迟加载的动态库**：用 GDB 的 `starti` 停在第一条指令时，`ldd` 列出的 `libc.so` 等共享库其实还**不在**进程地址空间中。内核将 `PC` 设为解释器的入口指令后，CPU 从解释器开始运行，再由解释器通过 `mmap` 系统调用把各个 `.so` 文件的段映射进内存——这一切在 `strace` 中都能看得清清楚楚。

当你借助 AI 重新去读一遍加载器代码时，往往会有一个惊喜：如此复杂的机制，在概念上其实也“不过如此”。只要建立起清晰的概念框架，提出正确的问题，你就能追根溯源到内存中每一个字节的来历。

### 1.2 回到应用视角的操作系统

*(参考时间: 00:03:50)*

随着虚拟化部分告一段落，后续课程将转向并发（Concurrency）和持久化（文件系统）——也就是由这些系统调用引发的“更大的麻烦”。但前半学期的核心信息其实已经完整传达：

> **课程的真正目标**：学会阅读手册（把 `man` 手册打印出来通过管道喂给 AI 工具询问细节），并能指导 AI 编写代码来验证和理解你在计算机系统中遇到的**任何**系统调用，同时追问“它为什么要这样设计”。

例如在讲动态加载时，我们专门证明了：即使系统里同时运行着大量依赖 `libc.so` 的程序，它在物理内存中也只占有一份只读副本，而不会造成成倍的内存浪费——这种设计动机一旦想通，技术细节就水到渠成了。

掌握了“不害怕未知、敢于靠手册与 AI 拆解任何底层机制”的能力，你便具备了真正的编程成熟度。接下来，我们要讲系统调用之外的故事：这些系统调用最初是怎么来的？它们又是如何长出今天庞大繁茂的操作系统应用世界的？

---

## 二、见证历史：从 UNIX 到 Linux

*(参考时间: 00:05:18)*

### 2.1 这些系统调用是怎么来的？

一切的起点，可以从 Dennis M. Ritchie 的经典论文 *The Evolution of the UNIX Time-Sharing System* 说起。虽然原文篇幅不短，但其中传递的道理却极为质朴：**所有后来变得极其复杂的系统，最初诞生时都非常简单**。

最早版本的 UNIX 甚至**没有 `fork()`**。它创建并运行新程序的模型与今天的 `fork` + `execve`（或 `posix_spawn`）完全不同，甚至有些简陋：

1. 早期的 UNIX Shell 在终端上等待输入命令；
2. 当要运行一个外部程序（比如 `ls`，那时还没有管道）时，Shell 会关闭所有已打开的文件；
3. 随后将文件描述符 `0`（标准输入）和 `1`（标准输出）重新打开并指向终端设备；
4. 接着读取目标可执行文件，把加载器代码复制到内存中并直接覆盖执行（相当于今天 `exec` 的效果），Shell 自身则从内存中被卸载；
5. 当外部程序执行结束调用 `exit` 时，系统再重新把 Shell 加载回内存继续等待下一条命令。

```mermaid
sequenceDiagram
    participant T as 终端 (Terminal)
    participant S as Shell
    participant P as 外部程序 (如 ls)

    T->>S: 输入命令
    Note over S: 关闭所有打开文件，将 fd 0/1 打开到终端
    S->>P: 加载可执行文件覆盖自身内存 (无 fork，直接 exec)
    Note over S: Shell 被卸载
    P->>T: 执行并输出到终端
    P->>S: exit 退出，内核重新加载 Shell
```

换言之，在最早的 UNIX 终端里，同一时刻最多只有两个角色在交替运行：Shell 和外部程序。这种实现难度大概只相当于大一、大二时做的一个小练习（尽管当时需要手写汇编）。后来他们灵机一动：在早期的极简进程模型下，一个进程的内存状态几乎只靠 `struct proc` 里几个描述代码段、数据段起止位置的指针就能概括，于是 Ken Thompson 仅仅用 **27 行汇编代码** 就实现了 `fork()`——把当前进程原封不动地复制一份。

这给我们的启发是：**不要害怕起步时“不好”或“简陋”，先做出来，再持续改进。** 今天的 LLM（大语言模型）也是如此：为了高效服务海量请求，现代推理引擎引入了 PD 分离（Prefill-Decode 分离）、KV Cache 等复杂机制；但如果不断往前溯源，最早的推理代码其实简单到你在后续并发实验中就能亲手看到并理解（比如用一份极简代码跑通 GPT-2 推理）。

### 2.2 Minix：教学操作系统与微内核的理想

*(参考时间: 00:08:45)*

当早期 UNIX 声名鹊起时，由于贝尔实验室（Bell Labs）的 Dennis Ritchie 和 Ken Thompson 所在的 AT&T 受到商业版权与盈利模式的约束，UNIX 源码无法自由广泛流传。于是，荷兰阿姆斯特丹自由大学的著名教授 **Andrew S. Tanenbaum**（人称 Andy）做了一件改变一代系统研究者命运的事：他从零编写了一个与 UNIX 完全兼容的教学操作系统 **Minix**，并写就了经典教材 *Operating Systems: Design and Implementation*（人称“Minix Book”）。

![Andrew Tanenbaum 的经典教材《操作系统：设计与实现》（Minix Book）](images/shot_00_10_34.avif)

Minix Book 是 jyy 自称“梦开始的地方”。书中前一半讲操作系统原理，后一半直接附上完整源码。当年读大学时，大家有着惊人的专注力：在前面原理章节夹一枚书签，读到某个模块是如何设计的，就翻到后面去一行行“人肉解释”源码。这本教材成了无数人的操作系统启蒙老师。

Minix 的三个重要版本演进如下：

- **Minix 1（1987）**：与 UNIX v7 完全兼容，也是 Linus Torvalds 后来开发 Linux 的起点；
- **Minix 2（1997）**：兼容 POSIX 标准，随书附带完整代码；
- **Minix 3（2006）**：兼容 POSIX / NetBSD 的全功能操作系统，甚至能够完整启动模仿 Windows XP 风格的图形桌面。

![Minix3 模仿 Windows XP 的图形桌面界面](images/shot_00_09_05.avif)

鲜为人知的是，Minix 3 还曾阴差阳错地成为“世界上装机量最大（most popular）的操作系统”。原因是 Minix 3 采用了非常宽松的开源许可证，结果 Intel 在自家芯片组的管理引擎（Intel Management Engine, Intel ME）固件里嵌入了一颗独立的小 CPU，并在上面悄悄运行着 Minix 3。后来网友在论坛发帖揭露了这一事实——在 Intel 芯片如日中天的年代，不管你主 CPU 上跑的是 Windows、macOS 还是 Linux，芯片组里都躺着一个 Minix 3。

#### 课堂现场演示：在树莓派上运行 16 位 Minix 1.7.5

*(参考时间: 00:11:39)*

如今有开源爱好者把 Minix 1 和 Minix 2 完整归档在了 GitHub 上。课堂上，jyy 在一台像“小霸王”一样的键盘一体机树莓派（ARM64 架构）上，直接演示了如何从零构建并运行历史上的 Minix：

![在树莓派上运行 make 构建 Minix 1.7 与 2.0 镜像](images/shot_00_12_45.avif)

1. 通过 `make` 脚本自动拉取 Minix 源码并编译打包，生成 `minix 1.7`（64 MB）和 `minix 2.0`（64 MB）两个磁盘镜像；
2. 借助开源的 QEMU 模拟器执行 `make run`，在 ARM64 机器上跨架构模拟运行 16 位保护模式的 x86 系统（日志显示 `MINIX executing in 16-bit protected mode` 并挂载 QEMU 虚拟硬盘 `hd0`）。

进入系统后，它带来了如假包换的 UNIX v7 体验：

![在 QEMU 中的 Minix 1.7.5（16 位保护模式）使用 vi 编写并编译运行 C 程序](images/shot_00_14_08.avif)

- 可以用从行编辑器 `ex` 演化而来的可视化编辑器 `vi` 编写 `a.c`，打印 `sizeof(int)` 验证它确实是一台 16 位机器；
- Shell 虽然还不支持上下方向键翻历史命令，但 `cat a.c | wc` 这样的管道操作早已诞生（正如我们今天习惯将命令输出通过管道交给 `claude -p`）；
- 用 `cc` 编译出 `a.out`，`file a.out` 会显示它是 `MINIX-PC 16-bit executable`，运行即可输出；
- 甚至自带带色彩分层的 `man` 手册（`man 1` 用户命令、`man 2` 系统调用、`man 3` 库函数，不过只有 `more` 还没有 `less`）。

![在 Minix 1.7.5 中查看带色彩的 man 手册与系统源码](images/shot_00_16_00.avif)

更了不起的是，`/usr/src` 下还包含内核及 `vi`、`cc` 等所有工具的完整源码——Minix 是**可以自举（self-hosting）编译自己**的。在 1987 年，你可以在 Minix 里修改内核源码、加上新特性、重新编译并烧录回磁盘，重启后你的新内核就能直接运行，甚至连上物理终端和打印机来排版打印文档。

#### 为什么 Minix 没能赢得性能之战？

*(参考时间: 00:18:19)*

既然 Minix 1 已经如此完整，Linux 为什么还要横空出世？因为 Minix 有一个当时致命的缺点——**慢**。

就像如今大学教授也常有些“疯狂而超前”的想法（比如在课堂上构想 CrazyOS），Tanenbaum 在 1987 年硬件算力还很匮乏的年代，执意要把 Minix 做成**微内核（Microkernel）**。他的理想是整个操作系统只保留极简的消息传递原语（`Send` 和 `Receive` 两个系统调用）：文件系统、进程管理、内存管理全部作为独立的服务运行在用户态（赋予特殊权限）。进程想申请内存或读写文件时，必须像“A 同学管文件、B 同学管 CPU、C 同学管内存”一样，打包消息发送给对应的服务进程，等对方处理完再发回一条消息。

```mermaid
graph TD
    subgraph Monolithic ["宏内核 (如 Linux)：直接陷入内核"]
        App1["应用程序"] -->|syscall 指令| K1["内核态<br/>文件系统 / 内存 / 调度"]
        K1 -->|数个时钟周期后返回| App1
    end

    subgraph Micro ["微内核 (如 Minix)：消息传递 IPC"]
        App2["应用程序"] -->|1. 打包消息 Send| K2["极简微内核<br/>仅负责消息路由"]
        K2 -->|2. 转发给用户态服务| FS["文件服务进程 (用户态)"]
        FS -->|3. 处理后 Send 回复| K2
        K2 -->|4. Receive 返回| App2
    end
```

这个构想在今天非常具有前瞻性（例如近年 OSDI 论文中的鸿蒙微内核），但在 1987 年的慢速 CPU 上，每次系统调用都要打包参数、跨进程 IPC 切换上下文再返回，性能开销极为惨重。而 Tanenbaum 始终认为：Minix 是用来教学、向学生展示如何设计和实现操作系统的，性能不是他要考虑的首要问题。

### 2.3 Linux 的诞生与“合适的时间、地点与人”

*(参考时间: 00:20:52)*

于是，历史来到了 **1991 年 8 月 25 日**。

在寒冷、漫长冬季大雪封门的芬兰，一位与在座同学年纪相仿、时年 21 岁的青年宅在家里取暖写代码。他把自己的名字 **Linus** 嵌进了 UNIX 的后缀里（正如 Minix 里的 `x` 也代表 UNIX），在 `comp.os.minix` 新闻组（相当于当年的“百度贴吧 Minix 吧”）发了一篇流传青史的帖子：

> "Hello, everybody out there using minix – I’m doing a (free) operating system (just a hobby, won’t be big and professional like gnu) for 386(486) AT clones. This has been brewing since April, and is starting to get ready."
> —— Linus Torvalds

用今天的话翻译，大意就是：“各位 Minix 吧友们好，我从四月份开始业余写了一个加强版的 OSLab，不打算像 GNU 那样做得多大、多专业（讽刺的是，GNU 自己的内核 Hurd 至今仍处于难产状态，而 Linux 成了事实标准），只是为了手头这台 386/486 电脑能有个好用的系统，现在快好了，分享给大家玩玩。”

当时的 Linux 极其简陋，甚至没有自己的文件系统，必须依赖 Minix 的工具链、把磁盘格式化成 Minix 文件系统才能启动，上面跑着早期的 GNU `gcc` 和 `bash`。Linus 当时也从未想过以后要支持 ARM64 或 RISC-V 等跨架构。

![Linus Torvalds 于 1991 年 8 月 25 日在 comp.os.minix 发布的帖子](images/shot_00_21_00.avif)

#### 机缘巧合与“雪藏几十年”的先驱

*(参考时间: 00:23:32)*

历史往往需要**正确的时间、正确的地点和合适的人**。Linux 恰好踩中了浪潮，但世界上也有很多合适的人在不合适的时间做了正确的事，最终被雪藏数十年。

例如 **Frank Rosenblatt** 在 1958 年发表的 *Perceptron*（感知机）论文。他受人类神经元启发，提出构建能够接收输入、学习权重并向后传递信号的计算单元——这正是今天深度神经网络的雏形。但在那个没有算力、缺乏多层网络训练方法的年代，先驱的工作先是短暂走红，随后被学术界冷水泼下，迎来了漫长的人工智能寒冬。

![Frank Rosenblatt 的感知机（Perceptron）论文结构图](images/shot_00_23_54.avif)

直到几十年后，算力与生态汇合，才诞生了无数名场面。时间拨回 **2012 年**——那一年 Alex Krizhevsky、Ilya Sutskever 和 Geoffrey Hinton 正在用 GPU 捣鼓 **AlexNet**（随后才有 AlphaGo、GPT-3 与今天的大模型热潮）。2006 年 NVIDIA 推出了 CUDA，当时正在读 PhD 的 jyy 还在和同学们抱怨：“NVIDIA 野心很大，但做了个反人类的编程框架！”（即便到今天，大家依然在上面叠着 Megatron、TileLang 等抽象层来屏蔽 CUDA 的复杂度。）

也是在 2012 年，由于驱动闭源与生态摩擦，Linus Torvalds 在公开演讲中留下了一句著名的暴论：*"NVIDIA, the single worst company we've ever dealt with..."*，并面向镜头比出了经典手势。谁能想到“天道好轮回”，当年被 Linux 创始人公开痛骂的公司，如今成了地球上市值最高的科技巨头（NVDA）？

![Linus Torvalds 吐槽 NVIDIA 的名场面](images/shot_00_26_25.avif)

Linux 内核邮件列表的归档是永久公开的，里面记录了 Linus 各种“口出狂言”（比如自负地宣称“除了我之外没人能写出完美代码”），甚至后来都有论文专门引用并吐槽他。但在那个时代背景下，正是这种极客式的率真与偏执推动了内核的狂飙突进。

### 2.4 *Just for Fun*：偶然的革命者与创新土壤的反思

*(参考时间: 00:27:24)*

关于 Linus 如何靠一个“业余爱好”改写计算机历史，David Diamond 为他写的回忆录 *Just for Fun: The Story of an Accidental Revolutionary*（《只是为了好玩：一个偶然革命者的故事》）中有句点睛之笔：

> "Revolutionaries aren’t born. Revolutions can’t be planned. Revolutions can’t be managed. Revolutions happen...."

革命者不是天生的，**革命无法被规划，也无法被管理——它们只是自然而然地发生**。

2009 年 jyy 读大学时，手里拿的还是一本早已过时的 Minix Book 来学习操作系统；而到了 2026 年的今天，同学们拥有最好的大语言模型、顶级的课程体系，能在《计算机系统基础》课上亲手写出 NEMU 模拟器——我们完全拥有了比当年更肥沃的技术土壤。如果今天有哪位同学纯粹“just for fun”，跑去论坛发帖说“我用 AI 做了一个 CrazyOS，大家来试试”，完全有可能真的做出来。

但现实中也存在着有趣的张力：一方面是 2025 年 12 月《全国高校科技创新工作会议》倡导高校老师“提高政治站位、勇担国家使命、精心谋划重大战略任务与工程项目”；另一方面，网上广为流传着一篇调侃帖子《我的博导也是干摩托车发动机的，他为什么没干出来》——自嘲在“人-机-物融合时代实现操作系统的弯道（换道）超车”。客观来看，国家经费投入确实需要有组织的考核指标，总不能发钱让所有人“躺平去写 CrazyOS”；但从个人创新的角度而言，如果被迫先写一份冗长严密的可行性论证计划才能动工，往往计划还没获批，技术方向就已经过时了。真正迷人的系统，往往生长在 Linus 当年那种“无所顾忌、纯粹出于热爱”的自由土壤里。

### 2.5 质疑、回应与时代的车轮

*(参考时间: 00:30:35)*

随着 `comp.os.minix` 上关于 Linux 的讨论越来越热烈，终于引出了 1992 年 1 月 29 日那场载入史册的“贴吧论战”。

Minix 的作者 **Andrew Tanenbaum** 以“官方正统”的姿态下场了。他颇具教授架子地站在技术制高点上批判道：“在我看来，在 1991 年还去写一个像 UNIX 那样所有代码搅在一起的**宏内核（monolithic system）**，实在是个糟糕透顶的主意（a truly poor idea）。”随后还补了一句略带阴阳怪气的话：“别误会，我对 Linux 没意见，但老实说，想要一个现代自由操作系统的人，还是多看看周围更好的选择（比如我的微内核）吧。”

向来“嘴臭”的 Linus 哪里受得了这个？当场就硬刚喷了回去，两人你来我往唇枪舌剑。更令人惊叹的一幕发生了：早在 1983 年就已经凭 UNIX 获得**图灵奖**的 **Ken Thompson**——地位相当于甚至高于中科院院士的宗师级人物——居然实名下场，在“百度贴吧”里给一位大学教授和一个毛头小伙子的吵架回帖了！

![Andrew Tanenbaum、Linus Torvalds 与 Ken Thompson 在 comp.os.minix 上的论战](images/shot_00_31_05.avif)

Ken Thompson 凭着丰富的工程经验给出了客观点评：“大家普遍认为微内核很可能是未来的趋势（直到今天鸿蒙微内核出现，某种程度上印证了这一点），但依我之见，宏内核更容易实现，也更容易在仓促之中变成一团乱麻（turn into a mess in a hurry）。”

后面的历史，让这几句话几乎全部应验：

![Linux 内核代码行数随版本与年代的演进曲线](images/shot_00_33_45.avif)

- **Linux 2.0**：引入了多处理器（SMP）支持，但采用粗粒度的全局内核大锁（Big Kernel Lock, BKL），内核本身还不能真正并行；
- **Linux 2.4**：才真正实现内核态的并行执行；
- **2002 年**：引入了极具巧思的无锁同步机制 **RCU（Read-Copy-Update）**；
- **2003 年**：**Linux 2.6** 发布，恰逢 Google 等公司开始大规模搭建云计算基础设施，Linux 随之彻底起飞，源码规模经历剧烈膨胀；
- **4.x 时代及以后**：就像 Ken Thompson 预言的那样，内核确实曾陷入“一团乱麻”的泥潭，包括 USB 子系统在内的多个子系统经历了断崖式重构（图中曲线可见明显回落），早期 Linus 放过的许多“狠话”也一一被现实打脸，最终才演化成今天这个吸纳了模块化思想、极其先进的现代操作系统。

这段往事最让人感慨的，或许是“院士能实名下场在贴吧与本科生论战”。如果有一天，老师和同学们也能因为一个“CrazyOS”项目在论坛里毫无包袱地互喷代码设计，喷着喷着把系统越做越好，那才是最理想的学术生态。年轻人最大的财富是热情与荷尔蒙——可能很多人尝试后会失败，但只要有一个人成了，就能彻底改变世界。

### 2.6 同样的故事还在反复发生：AI 时代“从 0 到 0.1”

*(参考时间: 00:36:14)*

从讲述个人电脑兴起的《硅谷之火》（*Fire in the Valley*，比尔·盖茨带着纸带去跑 Altair 8800 上的 BASIC），到 Ritchie 的 UNIX 演进论文，一切伟大几乎都是“从零开始”。

前面提到 Ritchie 的论文太长，同学课后多半懒得读，这里顺便揭秘 jyy 在 AI 时代是如何高效阅读论文的：

- 课堂上的演示模型已经从早期经常翻车的豆包，换成了 API 计费的 **Qwen 3.6 Plus**；
- 但在日常读论文时，jyy 没有用“龙虾”（OpenClaw，觉得不够可控），而是结合豆包与 **Claude Code** 搭建了一套自动化流水线：只要把上百页的博士论文或技术 PDF 丢进 iCloud 共享文件夹，后台就会自动逐页 OCR 并调用大模型生成**多级摘要**——从给专家看的“一句话极简概括”，到中等长度的脉络梳理，再到一页纸的核心技术细节（例如从 Ritchie 淘宝/捡垃圾淘来一台机器起步、早期甚至不支持路径名、将目录视为特殊文件、27 行汇编实现 `fork`、1972 年多次尝试后终于实现管道 `|`）。
- 随后只需在终端里打开 Claude Code，就能结合原论文全文与已有对话记忆自由追问，几分钟内即可啃下一本上百页的博士论文。

![利用 AI 对 UNIX 演进论文进行 OCR 与多级摘要的结果](images/shot_00_37_50.avif)

这种工具变革带来的最大变化在于：**在 AI 时代，“从 0 到 0.1”甚至“从 0.1 到 0.95”，变得前所未有地容易**。只要你在某个领域有专业直觉和独特的想法，烧一点 Token 就能立刻跑出界面漂亮的原型：

- **软硬件协同设计（Hardware-Software Co-design）**：比如重新构想在硬件指令集层面为 CrazyOS 做定制加速，完全可以从零再造一套新架构的操作系统；
- **软件测试与 Bug 挖掘**：Anthropic 发布的新模型 **Claude Mythos**（讲义作 Mythous）宣称“Finding bugs is easy”，虽然它找出的 FFmpeg 漏洞被网友吐槽位于几乎不可能触发的冷门路径、存在过度营销之嫌，但 AI 找 Bug 的潜力毋庸置疑。jyy 分享了自己的亲身经历：在实际项目中真遇到过 GCC/LLVM 把正确代码**编译错**的离谱情况（程序员通常最后才会怀疑编译器）。早在能力远不如现在的 GPT-4 时代，学生写了个算不上精致的 Prompt，就从 GCC/LLVM 里挖出了 150 个 Bug；放到如今 20B 开源小模型都能吊打当年 GPT-4 的时代，重做一遍轻松就能找出成百上千个漏洞；
- **极简压缩与 Agent 容错：`caveman` 项目**：GitHub 上刚火起来的项目 `caveman`（“why use many token when few do trick”），专门针对大语言模型被微调成“舔狗”——每次回答都要客套铺垫、把主人伺候得舒舒服服从而白白浪费大量 Token 的毛病，用极简 Skill 把输出压缩到类似电报或文言文的短语。表面上看，压缩信息必然降低单次准确率；但精妙之处在于它利用了 **Coding Agent 的自主容错性**——一旦任务没跑通，Agent 看到程序报错输出后会自己重试修正，总体上反而大幅省下了 Token。jyy 自己的 `CLAUDE.md` 里也配置了类似策略：用英文提问，但强制 Claude Code 用简短的中文作答。

![caveman 项目介绍与 Star 增长趋势](images/shot_00_42_50.avif)

相比之下，如今审稿时常看到不少论文把 A、B、C、D、E 五花八门的模块堆砌在一起，实际效果还不如一个直击痛点的 `caveman`。既然从 0 到 0.1 已经如此容易，各位同学在经历了高中三年“坐牢”般的 burn out 之后，更应该在大学期间把自己解脱出来。在这个所有常规岗位都面临被 AI 取代的时代，拿一张学位回老家躺平到退休已不再是版本答案；像年轻时的 Linus 那样，在 AI 的助力下找准真正热爱的方向，去做出一点了不起的东西。

---

## 三、创造世界：从 `initramfs` 开始点亮 Linux

*(参考时间: 00:46:14)*

讲完历史与方法论，现在回到技术主线：既然我们已经掌握了系统调用，那我们能否**真正从零开始，亲手掌控并点亮一个完整的 Linux 世界**？

### 3.1 回顾：从进程的初始状态到计算机系统的初始状态

我们已经熟知一个进程通过 `execve(path, argv, envp)` 获得的初始状态：
- 栈指针 `SP` 指向内核铺好的 `[argc, argv, ..., 0, envp, ..., 0, auxv]`；
- `path` 与 `interp` 已被映射到内存，`PC` 指向 `interp`（或静态 ELF）的入口点。

把视角再往前推一层，整台计算机硬件也有自己的初始状态——**CPU Reset**：
1. CPU 上电复位后，寄存器与内存处于芯片手册规定的初始状态，`PC` 指向主板上的固件（**Firmware**，历史上有名的 CIH 病毒就会在 4 月 26 日改写固件让电脑变砖）；
2. 固件运行后唤醒引导加载器（**Bootloader**），Bootloader 就像一个操作系统级的 ELF 加载器，把静态链接的操作系统内核加载进内存并跳转到内核入口；
3. 内核完成基本硬件初始化后，会通过 `execve` 启动**系统中的第一个用户态进程**，随后内核自身退居幕后，变成中断处理者与系统调用的“服务提供者”（并在后台处理脏页回写等异步任务）。

那么问题来了：当你在桌面或服务器上运行 `pstree` 时，看到的整棵进程树都挂在根进程 `systemd` 名下。**操作系统启动后加载的第一个进程，真的就是 `systemd` 吗？它在哪里、做了什么、我们能不能把它替换成我们自己的程序？**

### 3.2 `initramfs`：控制 Linux 加载的第一个进程

*(参考时间: 00:48:53)*

记住计算机系统的一条公理：**只要是合理的事情，就一定能做到。**

如果只用一条规则来控制 Linux 启动后的第一个进程，我们先构造一个**只有一个文件的最小 Linux**（对应课程演示项目 `linux-minimal`）：

1. 准备一个极简的 x86-64 汇编程序（甚至不依赖任何 C 库）：先发起 `write` 系统调用向标准输出打印红色的 `This is a minimal binary`，再发起 `exit` 系统调用退出。静态链接编译后，即便在 ARM64 宿主机上，内核的 `binfmt_misc` 也会自动调用 QEMU 用户态模拟器执行其计算指令，并将系统调用透传给宿主内核运行。

![最小 x86-64 汇编程序与静态链接运行演示](images/shot_00_49_45.avif)

2. 既然 `execve(pathname, ...)` 需要一个文件路径，而内核刚启动时既不知道根文件系统在磁盘、U 盘还是网络上，也不一定加载了对应的块设备驱动，那第一个可执行文件放在哪里？答案就是 **`initramfs`**（Initial RAM Filesystem，初始内存文件系统）。

> **生活经验印证**：当你在 Ubuntu/Debian 上执行 `apt upgrade` 更新内核或关键系统组件时，最后往往会遇到一个特别耗时的步骤 `update-initramfs`——它正是把更新后的模块和早期启动工具重新打包进这个初始内存文件系统中。

3. 将包含 `/init`（即刚才那个极简静态二进制文件）的目录树用 `cpio` 归档并用 `gzip` 压缩为 `initramfs.cpio.gz`。Linux 内核源码中硬编码了一系列初始进程查找路径（如 `/sbin/init`、`/etc/init`、`/bin/init` 等），并会自动创建 `/dev` 与 `/dev/console` 以保证标准输入/输出/错误有去处；我们也可以直接在内核命令行参数中指定 `rdinit=/init` 来覆盖默认路径。

4. 使用 QEMU 启动预编译好的 Linux 6.1.0 amd64 内核并挂载我们的镜像（加 `-nographic` 输出到串口）：
   ```bash
   qemu-system-x86_64 -kernel vmlinuz -initrd initramfs.cpio.gz -append "rdinit=/init console=ttyS0" -nographic
   ```
   内核运行约 4.5 秒后，控制台果然打印出 `Run /init as init process`，紧接着出现了我们汇编程序输出的红色字样：`This is a minimal binary`！

   但紧接着有趣的事情发生了——当这个只有几条指令的 `/init` 调用 `exit` 退出后，整个 Linux 内核直接罢工崩溃，打出经典的错误栈信息：

   ```text
   Kernel panic - not syncing: Attempted to kill init!
   ```

   在普通系统里，一个进程 `exit` 无关紧要；但 **1 号进程（`init`）一旦退出，操作系统内核就会立刻 panic**。通过这个极简实验，我们确凿无疑地证明了自己已经彻底接管了 Linux 启动的第一个进程。

![QEMU 运行最小 initramfs：打印信息后因 init 退出触发 Kernel panic](images/shot_00_55_35.avif)

#### 实战示范：让 AI 解包真实系统的 `initrd.img`，如何用“直觉”抓住 AI 翻车？

*(参考时间: 00:56:36)*

既然最小系统是这样打包的，那面前这台树莓派跑着的真实 Debian 系统，它的 `initramfs` 里又藏着什么？jyy 现场让 Claude Code 去解包树莓派的 `/boot/initrd.img`。

结果 **AI 翻车了**：AI 解包后自信满满地报告：“这是一个 minimal 的 initrd，仅包含内核模块，没有 `init` 脚本。”

jyy 刻意隐去了自己对打包细节的了解，只用了一个最朴素的**工程直觉**就抓住了破绽：
- AI 解出来的目录总共只有 **7.3 MB**；
- 而原始的 `/boot/initrd.img` 足足有 **23 MB**！

“7.3 MB 和 23 MB 明显对不上，里面肯定还有东西没解出来！”面对质疑，Coding Agent 展现出了像人类工程师一样的探索能力：它直接去检查二进制文件尾部，发现在第一个 cpio `TRAILER!!!` 标记之后还跟着大约 19 MB 的数据，于是自己写脚本探测魔数，最终识别出后面拼接了一段 **zstd（`.zst`）压缩的第二段 cpio 归档**。

![AI 解包树莓派 initrd.img 时发现文件体积不一致并深入剖析第二段压缩数据](images/shot_00_57_30.avif)

解开第二段数据后，一个袖珍但五脏俱全的 Linux 根目录树（`lib`、`usr`、`bin`、`etc`、`scripts`）立刻呈现在眼前：
- **核心启动脚本**：按顺序检测硬件、显示开机画面（树莓派重启时闪过的 Splash 画面），甚至包含了 `ntfs-3g` 等文件系统支持；
- **配置文件与字体键盘布局**；
- **用户态精简工具集**：`/usr/bin` 与 `/usr/sbin` 下全是 **BusyBox** 提供的命令行工具；
- **动态链接库与内核模块/固件**：因为此时已有文件系统，真实的 `init` 可以是动态链接的 ELF 程序，并伴随网卡、磁盘驱动与固件一并加载。

这也解释了为什么平时系统磁盘损坏无法挂载根分区时，你依然能掉进一个可交互的 `initramfs` / `initrd` 救援 Shell——此时内核和所有系统调用都已就绪，只是还没切换到硬盘上的完整系统而已。

### 3.3 `initramfs` 里的真相：并非我们最终看到的 Linux 世界

*(参考时间: 01:00:34)*

回想一下，平时在 Linux 终端里执行 `ls /`，你从来没有见过上面那个塞满 `scripts/` 和 `BusyBox` 的临时目录树——可它明明又在内核启动时真实存在过，它最后去哪儿了？

答案就藏在 AI 报告末尾那句关键步骤里：**`switch_root` 切换到真实根文件系统**。

Linux 真正的启动其实是**分两级（Two-stage Boot）**完成的。如果你留心观察过实体机开机过程：一开始屏幕不断滚动内核日志，突然在某一瞬间屏幕会**闪一下**，紧接着分辨率、终端字体全部变清晰，再之后才进入登录界面——那“闪一下”的附近，往往就是根文件系统切换、系统服务拉起显卡与 tty 驱动的时刻。

而 `switch_root` 命令背后对应的核心系统调用，正是 **`pivot_root`**：

```c
int pivot_root(const char *new_root, const char *put_old);
```

它会在当前进程的挂载命名空间（mount namespace）中，把整个系统的根挂载点 `/` 替换为 `new_root`（比如硬盘上的 `ext4` 分区），并把原来的旧根（`initramfs`）挪到 `put_old` 下方便随后 `umount` 释放。紧接着，新系统里的 `/sbin/init`（也就是 `systemd`）接过控制权，这才长出了你日常用 `pstree` 看到的庞大进程树世界。

```mermaid
graph TD
    A["CPU Reset"] --> B["Firmware (BIOS / UEFI)"]
    B --> C["Bootloader 加载静态内核"]
    C --> D["Linux Kernel 初始化"]
    D --> E["挂载 initramfs 并 execve(/init) (Stage 1)"]
    E --> F["加载磁盘/显卡驱动，检查并挂载真实根分区 /mnt"]
    F --> G["执行 pivot_root(new_root, put_old) 切换根目录"]
    G --> H["execve 新系统 /sbin/init (如 systemd) (Stage 2)"]
    H --> I["umount 释放旧 initramfs，拉起网络、GUI 与应用世界"]
```

### 3.4 现场点亮完整的最小 Linux：BusyBox、驱动与 `httpd` 彩蛋

*(参考时间: 01:05:16)*

为了彻底验证“计算机系统没有任何魔法”，jyy 现场演示了课程项目 `linux`（完整最小 Linux）：准备两份职责分明、在不同阶段接力运行的 `/init` 脚本，在 QEMU 图形界面下亲手把一个带网络服务的 Linux 世界点亮。

![完整最小 Linux 实验中的 initramfs 目录结构与 /init 启动脚本](images/shot_01_06_00.avif)

#### 第一阶段：`initramfs` 内的交互与系统构建

在打包给 QEMU 的 `initramfs` 里，只放了两类核心东西：一个静态编译的 `/bin/busybox`、若干 QEMU 运行必需的磁盘/总线驱动，以及第一阶段的 `/init` 脚本（以 `#!/bin/busybox sh` 开头）。

1. 启动后，脚本先故意停在一个交互式 Shell。此时查看根目录 `/` 会发现，除了一堆驱动和 `/dev/console`、`/root` 外，**连 `/bin/ls`、`/bin/sh` 都不存在**，唯一的可执行文件只有 `/bin/busybox`。
2. 退出这个临时 Shell，`/init` 脚本继续往下运行，用短短三行循环魔法变出了整套 UNIX 工具箱：
   ```sh
   for cmd in $(/bin/busybox --list); do
       /bin/busybox ln -s /bin/busybox /bin/$cmd
   done
   ```
   `busybox` 单文件内部集成了上百个常用命令（`ls`、`cat`、`wc`、`vi`、`ps`、`wget`、`httpd` 等），通过创建符号链接，程序启动时检查自己的 `argv[0]` 就能扮演对应的命令。
3. 随后，脚本依次执行 `mkdir`、`mount` 挂载 `procfs`（`/proc`）和 `sysfs`（`/sys`），用 `insmod` 安装硬件驱动，并用 `mknod` 按**主设备号（Major）与次设备号（Minor）**创建出 `/dev/vda`（virtio 虚拟磁盘块设备）以及 `/dev/random`（1, 8）、`/dev/urandom`（1, 9）、`/dev/null`（1, 3）、`/dev/tty`（4, 1）等字符设备。

![initramfs 阶段挂载 /proc 并生成 BusyBox 符号链接后的 shell 交互](images/shot_01_10_00.avif)

这里必须强调一个本质认知：**你在 Shell 里敲下的每一行命令，背后全都是系统调用在创造并操控操作系统对象**：
- `busybox ln -s` → `fork` + `execve` + `symlink` 系统调用；
- `mkdir` → `mkdir` 系统调用；
- `mount -t proc none /proc` → `mount` 系统调用，在内核虚拟文件系统中暴露出所有进程对象（在此之前运行 `ps` 会失败，挂载之后 `ps` 就能看到 1 号进程 `busybox sh /init` 了）；
- `mknod` → `mknod` 系统调用，将设备节点与内核驱动绑定。

接着在演示的 Shell 里，jyy 先手敲 `mkdir /mnt && mount -t ext4 /dev/vda /mnt` 验证磁盘已经可以读写：里面装着第二个阶段的根目录骨架——包含 Intel `e1000.ko` 网卡驱动以及第二阶段的 `/init` 脚本。随后 `umount /mnt` 卸载，正式进入第二阶段。

#### 第二阶段：`pivot_root`、VGA 终端与 `httpd` 彩蛋

*(参考时间: 01:13:56)*

随着脚本倒数“3、2、1”，系统调用 `pivot_root` 将根文件系统切换到 `/dev/vda` 上的磁盘目录，并执行新的 `/init`：

- 原先的串口调试终端打印出最后一行日志 **`Goodbye QEMU console`** 后彻底静默；
- 与此同时，原本一片漆黑的 QEMU **VGA 图形窗口** 瞬间被点亮！这里不再是硬件模拟的字符串口，而是 Linux 显卡/终端驱动一个像素一个像素画出来的 `/dev/tty` 屏幕，赫然显示着 **`jyy's minimal Linux`**。

![pivot_root 切换根文件系统后在 QEMU VGA 控制台输出 jyy's minimal Linux](images/shot_01_15_35.avif)

在全新的根文件系统中，第二阶段 `/init` 再次如法炮制：展开 BusyBox 符号链接、挂载 `procfs`/`sysfs`、创建设备节点，接着用 `insmod` 加载了虚拟网卡驱动 `e1000.ko`，配置 IP 地址，并执行：

```sh
httpd -p 8080
```

在虚拟机的 VGA 屏幕上明显能感觉到文字打印变慢了（因为每个字符都在做像素绘制）。看到内核日志提示网卡 `link becomes ready` 后，jyy 揭晓了 `Makefile` 里埋下的彩蛋——他提前用 QEMU 将虚拟机内的 `8080` 端口映射到了宿主机的 `8080` 端口。

在树莓派宿主机打开浏览器访问 `http://localhost:8080/`，先返回一个预期之中的 `404`（因为磁盘根目录下没有 `index.html`）；紧接着改访问 `http://localhost:8080/init`，**浏览器屏幕上竟然原封不动地加载出了虚拟机里面的 `/init` 脚本内容**！

![宿主机浏览器通过端口映射成功访问最小 Linux 中 httpd 提供的 /init 脚本](images/shot_01_18_48.avif)

这一刻，这个从空白内存、汇编指令、单一二进制文件起步的系统，终于穿透内核、驱动、文件系统与 TCP/IP 协议栈，成了一个真正活着的、联网的 Linux 世界。

### 3.5 故事的终点与起点：操作系统 = 对象 + API

*(参考时间: 01:20:00)*

兜了这么大一个圈子，最终回归到一个极其凝练的核心原理：

1. **确定的初始状态**：硬件 CPU Reset → Firmware → Bootloader → 内核加载 `initramfs` + `/dev/console` → `execve` 启动第一个进程（并经 `pivot_root` 过渡到用户世界）；
2. **操作系统 = 对象 + API**：一旦第一个进程跑起来，整个操作系统的剩余世界便只剩下一件事——由系统调用创建并管理的各类内核对象（`procfs`、`devfs`、管道、文件、内存映射、网络套接字）以及操作它们的 API：
   - **进程管理**：`fork`、`execve`、`exit`、`waitpid`、`getpid`……
   - **对象与访问**：`open`、`close`、`read`、`write`、`pipe`、`mount`、`mkfifo`、`mknod`、`stat`、`socket`……
   - **地址空间管理**：`mmap`、`munmap`、`mprotect`、`msync`……
   - **其他系统机制**：`pivot_root`、`chmod`、`chown`……

当你拿起一台 Android 手机、下意识刷开抖音时，不妨回想一下今天的课堂：你屏幕上滑过的每一个像素点，归根结底都是从 `initramfs` 开始，一路靠这一系列朴实无华的系统调用堆砌出来的。从 UNIX 到 Minix 再到 Linux，基础抽象层已趋于成熟稳定；而在 Linux API 这块稳固的基石之上，大语言模型、Agent、移动互联网等更精彩的故事仍在不断延续——**在 Linux API 上，没有什么东西是做不出来的**。

---

## 四、应用生态：从工具集、包管理到 AI 时代

*(参考时间: 01:21:39)*

### 4.1 是应用生态成就了操作系统的繁荣

光有一套干净的系统调用 API，还远远不足以构成现代操作系统。实际上，操作系统的 API 很大程度上是**与应用程序共同演化**的：当应用发现现有接口性能不够或难以表达需求时，就会推动内核新增更高效的 API 或对象。

更重要的是区分**狭义操作系统**与**广义操作系统**：
- 本课程主要剖析狭义操作系统（内核与系统调用 API），Linux 内核约 2000 万行代码看似庞然大物，实则只是冰山一角；
- 当人们讨论“为什么做一套国产桌面/通用操作系统这么难”时，真正考验人的是**广义生态**：支撑厂商与开发者每天在 GitHub 上发布成千上万应用的**核心工具集与基础运行库**——`libc`、图形栈与 3D 库、Shell、Coreutils，以及安装、版本管理与系统运维工具。其中任何一环出现一个微小安全漏洞，就可能拖垮整套系统。

软件的分发形态也经历了漫长演进：前互联网时代（DOS、Windows 3.x/95），软件靠软盘和光盘发行，安装时输入贴在包装盒纸条上的 CD-Key（当年破解简直易如反掌）；而进入互联网时代后，内容与软件分发彻底演变为 **App Store、`apt`、`rpm`、PyPI、`npm`、HuggingFace、Ollama** 这样的在线生态基础设施。

### 4.2 例子：Debian、软件自由与跨时代的 `apt`

*(参考时间: 01:24:07)*

以刚才那台树莓派上运行的 **Debian** 系统为例，它的核心宣言是：

> "The Debian Project is an association of individuals, sharing a common goal: We want to create a free operating system, freely available for everyone. Now, when we use the word 'free', we're not talking about money, instead, we are referring to software freedom."

这里的 `free` 不是“免费”，而是**软件自由（Software Freedom）**——你能读到每一行源码、理解它、修改它，并为之贡献力量。计算机科学（CS）之所以能发展得比许多其他学科更快，很大程度上正是因为从 Linus 到无数开源开发者“不藏着掖着、做出好东西就迫不及待想分享”的开放精神。

![Debian 项目宣言与软件包供应链生命周期](images/shot_01_24_15.avif)

早在 **1998 年**（比苹果 App Store 早了整整十年），Debian 就拿出了跨时代的 **APT（Advanced Packaging Tool）**——输入一句 `apt-get install firefox`，就能自动解析依赖并完成安装。背后支撑它的是一整套严谨的开源软件供应链流程：上游开发者提交到 GitHub 的代码先进入 `unstable` 分支，经过测试与筛选合并进 `testing` 分支供愿意尝鲜的用户试错，最终沉淀为高度可靠的企业级 `stable` 发行版。

### 4.3 软件包解剖与 AI 时代的生态之问

*(参考时间: 01:25:43)*

在视频课程的最后，jyy 留下了一个可以直接动手探索的方法：无论你的系统里是 `.deb` 还是 `.rpm` 包，不妨找一个软件压缩包，让 AI 帮你解开并追问“安装一个软件包到底意味什么”——你会发现，哪怕是 `dpkg` 这样一个负责安装系统软件的工具，本质上依然是操作系统上的一个普通应用程序，老老实实调用 `open`、`write`、`chmod` 等系统调用往磁盘里写文件、建链接。

> **编者说明（结合官方讲义 `lect12.notes.md` 补全课堂尾声脉络）**：
> 官方讲义在末尾进一步拆解了 Debian `.deb` 软件包（如 `ffmpeg`）与 AI 时代生态演变的两个关键思考，供读者结合课程完整脉络阅读：
> 1. **`.deb` 软件包的内部结构与供应链风险**：一个 `.deb` 包本质上是包含 `control.tar.xz`（内含 `control` 元数据文件，记录 `Package`、`Version`、`Architecture`、`Depends` 等信息）与 `data.tar.xz`（按绝对路径存放的实际文件）的归档。`dpkg` 安装过程依次经历 `Preinstall & Unpack → Configure → Triggers → Postinstall` 四个阶段。正因为安装钩子（hook）具备极高的系统执行权限，软件供应链投毒也成为严峻威胁——例如近期每周下载量超 3 亿次的 `axios` 遭遇投毒事件，恶意 `postinstall` hook 一旦执行便足以窃取本机的一切敏感信息。
> 2. **AI 时代的应用生态走向**：构建生态的关键永远是高水准的开发者，但现实中合格的开发者依然稀缺——如果大学四年都在写“高血压代码”，错误的设计最终只会变成无法维护的泥潭，这正是本课程希望带大家广泛“见识”优秀系统设计的初衷。面向未来（讲义提到了 OpenClaw 🦞 时代、豆包手机、Qwen 应用以及 Agent 驱动界面协议 **A2UI**），传统的“应用程序（App）”形态是否会逐渐退化为供 Agent 调用的“工具（Tools）”与“服务（Services）”，甚至传统的图形用户界面（GUI）是否会被重新定义，值得每一位系统学习者持续观察与思考。

---

## 附：官方参考与延伸阅读

以下外部资料全部整理自本讲官方讲义（[lect12.md](https://jyywiki.cn/OS/2026/lect12.md)），按对应章节归类：

- **第二章 · 见证历史与 AI 时代方法论**
  - Dennis M. Ritchie 经典论文：[The Evolution of the UNIX Time-Sharing System (PDF)](https://read.seas.harvard.edu/~kohler/class/aosref/ritchie84evolution.pdf)
  - jyy 的 AI 辅助读论文示例：[只能买到豆包的我是怎么阅读这个文档的](https://jyywiki.cn/OS/2026/ritchie84evolution.md)
  - Andrew S. Tanenbaum 教学操作系统主页：[Minix 官方网站](http://minix3.org)
  - 本讲 Minix 演示项目：[Minix Demo (jyywiki.cn)](https://jyywiki.cn/OS/demos/virtualization/minix)
  - Minix 1/2 历史源码归档：[Minix 1 and 2, Quick and Dirty editions (GitHub)](https://github.com/davidgiven/minix2)
  - Frank Rosenblatt 感知机论文：[The Perceptron (1958 PDF)](https://homepages.math.uic.edu/~lreyzin/papers/rosenblatt58.pdf)
  - Tanenbaum 与 Linus 论战全文：[Appendix A: The Tanenbaum-Torvalds Debate (O'Reilly)](https://www.oreilly.com/openbook/opensources/book/appa.html)
  - 课堂提及新闻：[全国高校科技创新工作会议暨基础学科和交叉学科突破计划启动部署会召开 (2025.12)](http://www.moe.gov.cn/jyb_xwfb/gzdt_gzdt/moe_1485/202512/t20251203_1422209.html)
  - 课堂提及文章：[我的博导也是干摩托车发动机的，他为什么没干出来](https://mp.weixin.qq.com/s/P8Wgpy9wscMB4ddDiz9RNg)
  - 极简 Prompt 压缩工具：[caveman (GitHub)](https://github.com/JuliusBrussee/caveman)
- **第三章 · 从 `initramfs` 开始创造世界**
  - 最小 Linux 演示项目：[linux-minimal Demo (jyywiki.cn)](https://jyywiki.cn/OS/demos/virtualization/linux-minimal)
  - 完整最小 Linux 演示项目：[linux Demo (jyywiki.cn)](https://jyywiki.cn/OS/demos/virtualization/linux)
  - Linux 内核启动参数文档：[The kernel's command-line parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)
  - BusyBox 工具集源码：[BusyBox 1_01 Utilities](https://git.busybox.net/busybox/tree/busybox?h=1_01)
  - 延伸参考案例：[NOILinux Lite 构建实践（知乎专栏）](https://zhuanlan.zhihu.com/p/619237809)
- **第四章 · 应用生态与未来展望**
  - Debian 软件包结构示例：[Debian trixie: ffmpeg 软件包页面](https://packages.debian.org/trixie/ffmpeg)
  - Agent 驱动界面协议：[A2UI: A Protocol for Agent-Driven Interfaces](https://a2ui.org/)

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
