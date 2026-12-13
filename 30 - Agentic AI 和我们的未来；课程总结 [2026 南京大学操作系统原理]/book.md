# 30 - Agentic AI 和我们的未来；课程总结

- **课程**：南京大学《操作系统原理》2026 春季学期
- **讲师**：蒋炎岩 (jyy)
- **课程主页**：<https://jyywiki.cn/OS/2026/>
- **官方讲义**：<https://jyywiki.cn/OS/2026/lect30.md>
- **原视频**：<https://www.bilibili.com/video/BV1q2jh6FEhX/>
- **版权声明**：CC BY-NC 4.0，署名归南京大学蒋炎岩

## 目录

1. [第 1 章 课程总结：我们学了什么？](#1)
2. [第 2 章 现场实战：让 Coding Agent 帮我们出期末题](#2-coding-agent)
3. [第 3 章 全学期知识点与实验全景梳理](#3)
4. [第 4 章 回望过去：教与学、规律与时代浪潮](#4)
5. [第 5 章 走向未来：AGI 的迫近与我们的位置](#5-agi)
6. [附：官方参考与延伸阅读](#_2)

## 第 1 章 课程总结：我们学了什么？

*(参考时间: 00:00:00)*

### 1.1 期末答疑与考试安排

在正式开始总结之前，先同步一下期末安排。期末考试前会再安排一次专门的答疑，地点可能在教室或计算机楼。考虑到大家现阶段通常会优先复习考试时间更临近的科目，可能还没有全面开始复习操作系统，因此后续增设一次答疑是很有必要的，大家不必过于焦虑。如果有任何具体问题，可以通过邮件联系我或助教，也可以直接在课程 QQ 群里 `@` 我或助教；我可能不会立刻回复，但一定会定期集中回复。

### 1.2 应用视角的操作系统：从 SimpleC 到系统调用

*(参考时间: 00:00:29)*

这学期大家耳朵都听出茧子的那句话，正是我们理解整个学期的起点：**从应用程序的视角来看，操作系统就是一组管理硬件资源、提供应用生态支撑的 API**——也就是一组系统调用（System Calls）。

学完整门《操作系统》之后，我们该如何更深刻地理解这句话呢？从第一节课开始，我们就是从一个具体的程序模型出发的。大家平时都在写程序，笔记本电脑里打开的 Word、浏览器，或者在 VS Code 里编程时后台默默帮你编译运行的插件，全都是运行在操作系统之上的应用程序。无论这些程序是用什么语言写的——哪怕是 Python 或 JavaScript——你都可以等价地把它们想象成一个用 C 语言写的程序（例如我们课上的 SimpleC 模型）。

这个程序运行在一个虚拟化的执行环境——**进程（Process）**之中。每个进程都拥有自己独立的地址空间，在运行过程中不断向操作系统发出系统调用。一个进程想干什么样的事，就会去调用什么样的系统调用：

- **进程管理**：想要创建或改变其他进程，就需要进程管理相关的系统调用（如 `fork`、`execve`、`exit`）；
- **内存管理**：想要在地址空间里把原本指针访问非法的区域“填”上一块内存，就需要 `mmap` 这样的系统调用来申请内存；
- **并发控制**：可以在进程内创建多个线程，并在多个线程之间实现互斥（Mutual Exclusion）与同步（Synchronization）；
- **持久化存储**：可以在文件系统上留下持久化（Persistent）的痕迹，甚至可以显式等待数据真正落盘（如 `fsync`）后再继续往下执行。

在计算机系统中，有一条非常朴素的公理：**凡是和应用程序开发相关且合理的需求，就一定有办法做到**。如果这件事只需要内存和 CPU 上的计算——相当于一个纯粹的图灵机（Turing Machine）能完成的事情——那么进程完全可以在自己的地址空间内部直接算完。但如果你的进程想要和外部世界打交道（比如去“发射一颗导弹”），仅仅靠自身状态机内部的纯计算是无能为力的，此时就必须借助操作系统提供的系统调用。

![应用视角的操作系统与硬件视角总览](images/shot_00_00_40.avif)

这套理解从最小的系统到最大的系统都普遍适用：无论是玩具里一个只会唱歌的单片机芯片，还是我们的手机、笔记本电脑，抑或是数据中心里的超级计算机与人工智能推理集群，它们上面都运行着操作系统，且操作系统在狭义上的核心形态高度相似。

今天 AI 时代来了，大家常说“我们需要一个 Agent 操作系统（Agentic OS）”。虽然现在我们还说不清什么才算真正意义上的 Agent 操作系统，但有一点是肯定的：我们不太可能从裸机（Bare-metal）开始，完全从零构建一个全新的内核。正如 Android 和 iOS 是极其成功的移动操作系统，但它们也没有从 ARM 处理器裸机上一切重来，而是借助了 Linux（或 Darwin）这样已经十分成熟的经典操作系统，并在其上为新型应用生态再做一层封装。这就好比在 UNIX 刚刚发明的年代，人们大多写 C 代码直接编译成二进制文件在操作系统上跑；而今天，大家更倾向于使用 Python、JavaScript、Swift 等高级语言，经过打包、字节码（Bytecode）虚拟机，或编译为 WebAssembly 及本机指令序列，在更高一层的运行时环境中执行。如果用一句话概括我这学期究竟讲了什么，其实就是**如何在这些经典操作系统之上，构建各种各样的应用程序**。

### 1.3 硬件视角的操作系统：无情的指令执行器与协同进化

*(参考时间: 00:04:56)*

除了应用视角，还有一个我课堂上讲得相对较少、但在助教课等场合专门介绍过的视角——**硬件视角的操作系统**。

这个视角说复杂也极其复杂：Linux 内核有着上千万行代码，内部塞满了为了把硬件性能压榨到极致而设计的精妙机制。但换个角度看，其实**硬件根本“看不到”操作系统**。CPU 本质上是一个无情的执行指令的机器。我曾打过一个比方：CPU 自己就像一个动态的“编译器”，它把取来的指令译码后，在硬件内部做动态数据流分析与依赖分析；由于数字电路天生就是并行的，CPU 可以在一个时钟周期里同时发射并执行多条互不依赖的指令。

但无论如何，CPU 并不关心你送来的指令到底属于固件、操作系统内核还是普通应用。只要这条指令在当前特权级下是合法的、有权限的，CPU 就会照单全收、严格执行。如果把 CPU 拟人化，它手里就像捧着一本厚厚的《体系结构手册》（ISA Spec），每来一条指令，它就翻开手册查出这条指令的精确语义，一丝不苟地按手册把这一步状态迁移执行完毕——仅此而已。

与此同时，CPU 与操作系统之间又是一种**共同进化（Co-evolution）**的关系：

- 最早的计算机只有单个处理器，还没有打开多处理器并发那个“魔鬼的盒子”，也没有陷入并发编程“从入门到放弃”的泥潭；
- 随着摩尔定律逐渐触及物理瓶颈，以及工业界对更高能效比芯片的追求，硬件世界迎来了多处理器（SMP）、GPU、非易失性内存（Non-volatile Memory）等新成员；
- 每当底层硬件增加一项新特性，操作系统也就随之进化，向上提供与之匹配的抽象和调度能力。

```mermaid
graph TD
    App["应用程序 / Agent 运行时 (Python / JS / C)"] -->|"System Calls (虚拟化 / 并发 / 持久化 API)"| OS["经典操作系统内核 (Linux 等: 千万行机制压榨硬件极限)"]
    OS -->|"合法特权指令序列 (Firmware / Kernel)"| HW["硬件与处理器 (CPU / GPU / NVMe)"]
    HW -->|"按 ISA Spec 机械执行，无视 OS 概念"| HW
    HW -.->|"新硬件演化 (多核 / GPU / NVM) 驱动共同进化"| OS
    OS -.->|"提供安全抽象与应用生态支撑"| App
```

### 1.4 这门课的精神内核与复习方法

*(参考时间: 00:07:07)*

既然要面对期末考试，大家最关心的自然是“该怎么复习”。如果把前面讲的应用视角与硬件视角当作最顶层的复习提纲，那么真正支撑这门课的**精神内核**究竟是什么？

其实不是某几个零碎的死记硬背的知识点——当然，知识点考试时多少还是会考到，掌握它们也绝非坏事。尽管短期内为了考试强行记住的细节总有一天会忘掉，但真正会留下来的是直觉与印象：你会记得“原来操作系统还能这么干”，记得老师在课上写过那样一段看似不可思议的代码。平时写 Web 前端或 JavaScript 业务代码时，你绝不会想到去入侵另一个程序的地址空间；但在操作系统的进程模型里，这就是一件完全合理且能够做到的事情。

因此，这门课真正的精神内核在于：**每当你面对一个问题时，都可以继续追问“我们总是可以在 AI 的帮助下做得更好”**。就像刚才我总结完应用视角和硬件视角，似乎已经可以宣布“复习结束、下课”了；但你可以立刻退一步反问自己：“如果我想把操作系统复习得更好，有没有更好的办法？”你完全可以去问 AI，和它 Battle 几轮。

具体到期末考试，我一直强调，我们上课的核心重心是**代码演示（Code Demos）**。当然原理也很重要，我讲原理是因为许多机制都有来龙去脉——比如 1970 年代的前辈们最初是怎么想的，后来遇到了什么瓶颈，于是操作系统提供了一个什么样的 API 来解决，最后落到一段可运行的 Demo 上。如果你能够很好地掌握课堂上展示的这些代码，理解它们背后的基本原理以及涉及的系统调用与核心概念，考试就完全不必担心。

往届同学对我这门课的考试有一个普遍评价：**比较有确定性**。只要你真正理解了概念，哪怕考场上某个偏僻细节一时记不起来（况且我也不会专门去考犄角旮旯的冷门细节），你完全可以顺着课程的 **First Principles（第一性原理）** 现场推导一遍：如果这个理由在逻辑上站得住脚，我同样会给分。

不过，我还是了解到，可能直到今天，依然有同学从来没有真正运行过一个 Coding Agent，甚至从来没有下载运行过我课上的代码。这其实情有可原——我的课件代码下载门槛故意留了一点小门槛：懒一点的同学在浏览器里点进链接，看到一串目录和 `.c` 源码的 Raw 字节流，甚至遇到没有换行或编码不太友好的文件，看一眼就关掉页面退缩了。

这其实是一整个学期里对大家的一次隐性考验。每次课后打开 Slides，点进 Demo 链接，你可能会往后退一次；但只要你在一万次后退中往前迈出一次——不再摆烂，打开一个 Coding Agent，把课程网页链接直接丢给它，让它帮你把目录整理好、下载到本地、编译并运行起来——你就会瞬间收获巨大的正反馈：“原来这些事情并没有那么难！”事实上，我在期中的某节课上已经专门演示过正确的下载与运行方法。只要你愿意跨出第一步、不断往前跨步，进步就会非常显著。

### 1.5 UNIX 哲学 vs. Windows 生态：为什么一切皆可组合

*(参考时间: 00:11:30)*

如果要在技术思想上挑选一个最值得大家带走的遗产，我认为就是 **UNIX Philosophy（UNIX 哲学）**。我们不妨以它作为本学期知识串联的起点。

刚才说过，操作系统本质上是一组 API。UNIX 给了我们 `fork`、`execve`、`exit`、`read`、`write` 这些大家耳熟能详的系统调用；Windows 同样提供了一套极其完备且更符合传统软件工程命名规范的 API（比如 `CreateProcess` 等）。但长久以来，在专业开发者的口碑中，Windows 似乎一直不如 Linux 那样受推崇，甚至在我上学的年代，技术圈里经常有人专门写段子调侃微软和 Windows。

为什么会这样？因为**操作系统从来不只是那一组孤立的 API，它真正决定命运的是这套 API 所承载的应用生态**。UNIX 和 Windows 在应用生态的设计哲学上有着本质分歧：

- **Windows 的设计哲学：大而全的 Monolithic App（单体应用）**。提到 Windows 上的代表性生产力工具，你会想到 Adobe 全家桶、Visual Studio、Microsoft Office——这些软件极其强大，离开它们几乎没法工作。Windows 本身就是传统软件工程时代一个非常优秀的工程制品，它鼓励在其上继续构建更大、更完整的软件工程制品。每个应用都试图靠自己解决用户的全部问题：你在剪视频、修图或写文档时，所有功能都在手边，不必跳转去学另一个程序。这对新手极其友好，上手门槛低，你可以先只用 10% 的功能，随着熟练度提升逐步探索剩下的 90%。
- **UNIX 的设计哲学：小工具与万物协作**。许多计算机专业的同学刚接触 Linux 命令行终端时都有过恐惧感——我不知道你的这份恐惧是什么时候消除的，是在打开 Claude 的那一刻，还是某天突然就不再害怕了。但你一定记得最初为什么怕它：UNIX 一上来只给你一个黑漆漆的终端，然后傲慢地告诉你：“这就是世界，这就是 Open Source 的全部，你拥有世界上最先进的操作系统和所有的工具——用 `apt` 装一切，用 `npm` 更新 `npm` 然后拿走整个 JavaScript 生态。”这对新手极不友好，因为你必须先理解大量前置概念。

之所以要付出这么高的学习代价，是因为 UNIX 从诞生之初就坚持一个核心信念：**生态里的每一个程序都不应该是孤立的岛屿**。任何程序一旦进入这个系统，就既是系统的一部分，也成为所有其他程序可用的积木。UNIX 鼓励程序之间通过简洁的机制协作——正是这份创造力（如 Ken Thompson 等人带来的管道 `pipe` 机制，这也是图灵奖级别的贡献），让每个只做好一件事的小工具（尽管有些工具其实也不算太小）可以串联起来，共同完成宏大的任务。

时至今日，哪怕到了大模型时代，这套哲学依然熠熠生辉。我在课上演示过无数次：前面用各种命令行工具处理数据，最后直接通过管道 `|` 喂给 `claude -p`，让大语言模型成为这条 UNIX 管道的终点。虽然从终极用户的视角看，未来有一天“所有的代码都会消失”，你只需把意图告诉大模型，它就能替你用代码实现；但作为计算机专业的学生，你必须无比清醒地知道这种**可组合性（Composability）**背后的力量所在。

### 1.6 用 UNIX 管道自动化汇总全学期 Code Demo

*(参考时间: 00:16:36)*

我是如何制作这最后一节复习课的 Slides 的呢？因为我已经把整门课做成了 **Content-as-Code**——所有课件、讲义与演示案例全部存放在同一个 Git 仓库里，它们本身就是代码。于是，我只用一行结合了 UNIX 管道的 Shell 脚本，就把本学期展示过的所有 Code Demo 全部自动抽取了出来：

```bash
find OS2026/ -name 'lect*.py' | \
    sort -V | \
    xargs grep -h render_os_demo | \
    awk '{$1=$1}!s[$0]++' | \
    pbcopy
```

让我们像拆解积木一样逐段看清这条管道在干什么：

1. **`find OS2026/ -name 'lect*.py'`**：在课程目录下递归查找所有符合 `lect*.py` 命名模式的文件，过滤掉编译生成的 Python 字节码（`.pyc`）等无关文件。
2. **`sort -V`**：`find` 默认输出的文件顺序是按文件系统目录项遍历的，完全不符合讲次顺序。我们不自己写排序，而是交给专精排序的工具——`sort -V`（Version sort，按自然版本号排序，确保 `lect2` 排在 `lect10` 前面）。当然，今天你完全不必死记 `-V` 参数，只需把文件名列表丢给 AI，问它“怎么按讲次数字排序”，它立刻就会给你这条命令。
3. **`xargs grep -h render_os_demo`**：把排好序的文件名传给 `grep`，逐行检索调用了 `render_os_demo` 的代码行，排除掉 `main` 函数或每节课开头的 `Review & Comments` 等干扰项，只留下真正课堂演示过的 Demo 条目。
4. **`awk '{$1=$1}!s[$0]++'`**：清理多余空白并按行去重，保证每个 Demo 只保留第一次出现时的记录。
5. **`pbcopy`**：最后直接通过管道送入 macOS 的系统剪贴板。回到编辑器里按下粘贴，本学期所有代码案例的提纲便瞬间就位。

![用 UNIX 管道脚本自动化汇总全学期 Code Demo](images/shot_00_16_45.avif)

```mermaid
graph LR
    A["find OS2026/ -name 'lect*.py'<br/>(检索课件源码)"] -->|"pipe"| B["sort -V<br/>(按讲次自然排序)"]
    B -->|"pipe"| C["xargs grep -h render_os_demo<br/>(抽取 OS Demo 调用)"]
    C -->|"pipe"| D["awk 去重与修剪<br/>(保留唯一条目)"]
    D -->|"pipe"| E["pbcopy<br/>(直接写入剪贴板)"]
```

当然，放在今天的语境下，你甚至都不必自己拼这五个命令——你完全可以直接对 Coding Agent 说一句：“帮我从这堆课件里把所有 `render_os_demo` 按讲次收集起来并去重，写进这里。”它同样能漂亮地完成。这就是 UNIX 哲学留给我们的最大启发：**世界上的工具与能力，永远是可以组合在一起协同工作的**。

---

## 第 2 章 现场实战：让 Coding Agent 帮我们出期末题

*(参考时间: 00:19:59)*

讲义里提到，复习时还可以“随便找一个 Lecture，注入我的 Personality，向你提问、用你舒适的方法改写，甚至直接出潜在的期末考试题”。口说无凭，我们在课堂上现场试一把——我之前完全没有提前跑过这个流程，看看 Coding Agent 到底会不会现场“翻车”。

### 2.1 敢于给 AI 下达重任务与 Harness 拆解

*(参考时间: 00:19:59)*

今天大家使用 Coding Agent 时，最需要突破的心态就是**敢想——今天 AI 的能力比你想象的要强得多**。不要只把它当成一个普通的聊天窗口，你可以大胆地给它下达更重、更复杂的任务。当某个重任务它一次做不好时，真正该优化的往往是你的 **Harness（任务脚手架/外围约束）**：比如把长任务拆小。

现代 Coding Agent（如进入 Plan Mode）其实已经学会了主动拆解任务：它会自己列出一串 To-do List，一步步执行。但有时它也会犯迷糊——比如我们让它一次性读完一整个学期的课件来出复习题时，它可能会一口气读入过多文件，导致模型的注意力（Self-Attention）被严重分散，出出来的题目反而偏离重点。

另外，虽然我平时每节课都会让 AI 辅助生成部分 Slides，但我发现在很多地方 AI 还没有和我的教学思路达到完美的 **Alignment（对齐）**——它认为重要的概念，在我看来未必核心；而我真正想强调的精髓，它却常常一笔带过。现在，我们就把它现场生成的期末模拟题拉出来“检验”一下。

![现场演示使用 Coding Agent 生成操作系统模拟考题](images/shot_00_20_45.avif)

### 2.2 现场点评 AI 生成的期末考题

*(参考时间: 00:22:23)*

先声明一下，屏幕上这套题完全是 AI 现生成的，不代表我的出题意志——我也不知道它具体挑了哪几讲来读。不过看下来，居然还真有几分意思：

1. **第 1 题：多线程求和与锁机制（Quick Quiz）**
   - AI 给了一段并发代码，连环追问：“能看出这段代码有 Bug 吗？”“如果没有，最终 `sum` 一定等于 2 吗？”“如果把线程 `T2` 里的锁换成另一把锁，最终结果可以等于几？”“如果有人觉得 `mutex` 太麻烦写了个无锁版本，一定正确吗？”
   - **点评**：挺有创意，但确实太基础了，我在真题里通常不会出这么送分的题。

2. **第 2 题：神奇的 `fork()` 输出与文件描述符继承**
   - 它显然看到了我课上那个让人怀疑自己眼睛的经典 `fork()` 例子（直接运行打印 6 行，重定向到管道 `| wc -l` 却变成 8 行）。
   - **点评**：这个例子我真很有可能会考，但我考的重点是 **Buffer（缓冲区）**——当 `fork()` 拷贝进程时，它复制的是进程**所有的状态**。这“所有的状态”背后有着极其深刻的内涵：不只是你的 `main` 函数和局部变量，还包括整个运行时库（如 `libc` 缓冲区）的状态，以及进程持有的所有操作系统对象！
   - 更聪明的是，AI 紧接着追问：两个父子进程同时向继承来的文件描述符写入时，会写到文件的哪个位置（File Offset 共享问题）？如果在 `fork()` 之前加一句 `close`，然后父子进程各自重新 `open` 有什么不同？**UNIX 为什么选择让 `fork()` 继承文件描述符，这与“Everything is a file”的设计哲学有什么关系？**
   - 这几问出得非常漂亮！只要你上课认真顺着 **First Principles** 想过——操作系统是个服务者，它的所有设计都是为了服务应用程序更好地发挥实力——你就能顺理成章地推出 UNIX 为什么要让父子进程协作共享对象，这恰恰呼应了前面讲的 UNIX 生态与 Windows 单体应用的起点差异。

![AI 生成的并发与 fork 期末测试题展示](images/shot_00_22_35.avif)

3. **第 3 题：进程地址空间**
   - 这几乎是必考领域，AI 算准了我的思路：你必须懂进程地址空间的结构以及如何动态修改它。不过 AI 把它写成了一道偏重具体编程细节的题目；我真正出考卷时会更严肃、更偏重原理考察。

4. **第 4 题：并发编程**
   - 它也知道我每年必考一道并发编程大题。这里提前给大家吃一颗定心丸：**记住我们课上讲的“条件变量万能同步方法”，这 20 分基本上就是白送的**。哪怕你对这题的巧思写不出来，把那套万能条件变量模板规范地套上去，拿个十好几分也是板上钉钉的。
   - 当然，偶尔有一两年我也会出一道用信号量（Semaphore）就能写得极其优雅简短的并发题。考场上你可以二选一：求稳就用万能条件变量稳稳拿下 20 分；对实力有自信也可以写一个精妙的信号量或无锁控制——只不过每当我批卷看到特别“聪明”的并发代码时，我就会人肉化身成一个 **Model Checker（模型检查器）**，凭借多年做并发 Bug 研究的经验，专门挑最刁钻的线程调度交错（Interleaving）去遍历你的状态空间；一旦找到一条“1 -> 2 -> 3 -> 4”就会出错的执行路径，我就把它标在卷子上扣分。所以，还是用万能方法最稳妥。

5. **第 5 题：带资源泄漏的线程安全链表与内存管理**
   - 这道题 AI 设计了一个线程安全链表里的隐藏资源泄漏和配对删除函数，综合考察地址空间、文件描述符与并发。说实话，我以前还没这么考过，看着这题倒真是打开了出题新思路。

6. **第 6 题：文件系统与 Crash Consistency（崩溃一致性）**
   - 这同样是我每年必考的核心内容。AI 的出题品味相当不错！

顺便吐槽一下我在隔壁班（或传统教材试卷）见过的典型考题：“有 10 个任务进入系统，第 1 个任务耗时 5，第 2 个耗时 10……请问采用某某调度算法，平均等待时间是多少？”

先声明，调度算法本身并非毫无意义——OSTEP（《Operating Systems: Three Easy Pieces》）教科书里讲调度的章节写得很好，虽然我课上没怎么细讲（留作补充阅读），现代系统调度器里也确实处处有“短作业优先”的思想影子。但把这样的算术题放进大学期末考卷就非常离谱：它一半考你记住了调度名词，另一半居然在考你**小学四则运算不能算错**——算术一算错整道大题就没分了。我坚决不会这样考大家。

### 2.3 如何用 AI 高效备考：从“模拟卷”到“五三式穷举”

*(参考时间: 00:30:00)*

看完了 AI 现场出的卷子，不知大家有没有反应过来一个更致命的问题：**用 AI 复习最忌讳的用法，就是把一整个学期的 Lecture Notes 一股脑喂进去，然后问它“猜猜蒋老师会考什么题”**。

回想一下你们高三备战高考的日日夜夜，你们是这么复习的吗？谁会一上来就做一份综合模拟卷，然后指望靠这一份卷子去高考？模拟卷只是最后的验收！真正高效的高考复习策略，是像《五年高考三年模拟》（“五三”）那样——**在明确的知识点范围（Scope）内追求 Exhaustiveness（穷举性/全覆盖）**。

回到今天，你们每个人手里其实都握着一个“核动力牛马”——只要充一点点钱给 DeepSeek 等模型（现在的 Token 价格已经非常良心了），你就可以让它：

- 针对**每一个 Lecture 的每一个具体知识点**，分别生成一系列不同角度的变式考题；
- 这样一来，你几乎可以实现对往年真题考查范围的 **100% 覆盖**，把所有概念理解类题目一网打尽（除了我每年刻意留出的最后几道开放性难题）；
- 这个方法不仅适用于《操作系统》，也适用于《计算机网络》等任何课程。同宿舍四位同学甚至可以做一个有趣的“社会学实验”：每人用不同的 Prompt 让 AI 生成两套模拟卷，凑成“计网八套卷”，互做之后比一比谁押中了最终考题。

世界确实变了，但考试终究还是要面对的。不要把它看作沉重的负担，而是借这个机会，用最高效的工具把这门课的核心脉络重新盘一遍。说不定未来某天走上工作岗位，当整个互联网世界似乎已经被 Vibe Coding 的前端程序员占领时，你突然发现自己还能靠着当年学过的操作系统知识，优雅地去“侵入”或诊断另一个进程的底层状态——那一刻，你会觉得这门课学得真值。

---

## 第 3 章 全学期知识点与实验全景梳理

*(参考时间: 00:33:40)*

下面我用刚才脚本抽出来的 Code Demo 列表，带大家把这学期《操作系统》的全部技术版图快速走一遍（Walkthrough）。需要注意的是，虽然这份清单囊括了所有代码演示，但仍有许多关键逻辑藏在每讲的 Slides 推导中，大家课后最好结合 AI 辅助再过一遍讲义。

### 3.1 绪论（Introduction）：从数字逻辑到最小操作系统

*(参考时间: 00:34:03)*

我们的课程总是从大家**已有的前置知识**出发，一步步展开新世界：

1. **数字电路模拟器（[logisim](https://jyywiki.cn/OS/demos/intro/logisim)）**：在《数字逻辑》课上大家手动在 Logisim 里连线连到吐血，而在我们的课上，我们用 C 语言以程序化的方式描述时钟、导线、NAND 门和寄存器，并展示数字系统如何在时钟驱动下离散地更新下一周期的状态。同时，这也是 [nvboard](https://github.com/NJU-ProjectN/nvboard) 的基本原理，更是我们第一次亲身体验 UNIX 哲学——`logisim` 负责打印 `A=0; B=1;` 这样的状态文本，通过管道交给另一个程序解析并“画”出七段数码管。这就是整个课程理解计算机系统如何与操作系统交互的动机起点（尽管我知道有些同学曾被《数字逻辑》或《计算机系统基础》摧毁了信心，希望《操作系统》帮大家找回了一些掌控感）。
2. **RISC-V 处理器模拟器（[mini-rv32ima](https://jyywiki.cn/OS/demos/intro/mini-rv32ima)）**：有了逻辑门就能拼出计算机。这个源自开源项目 [mini-rv32ima](https://github.com/cnlohr/mini-rv32ima) 的单头文件（Single-header）C 语言模拟器，只需定义清楚 32 个通用寄存器、一组 CSR 控制状态寄存器和一块内存，就构成了一台完整的计算机模型。因为它完整支持 M-Mode，甚至可以跑起没有 MMU 的 Linux。

![绪论部分知识清单：从数字电路模拟器到最小操作系统](images/shot_00_34_15.avif)

3. **汉诺塔与程序状态机（[hanoi-nr](https://jyywiki.cn/OS/demos/intro/hanoi-nr)、[cinterp](https://jyywiki.cn/OS/demos/intro/cinterp)）**：为了把“程序究竟是什么”彻底打开，我们重温了无数初学者的噩梦——汉诺塔递归。物理世界里把 $n-1$ 个盘子整体搬走看似天经地义，但在代码执行时却总让人觉得似懂非懂，尤其是它不像数学里的斐波那契函数那样可以随便调换 `f(n-1)` 和 `f(n-2)` 的调用顺序（因为 `printf` 带有全局副作用，而 C 语言遵循顺序执行，甚至连 `f(n-1) + f(n-2)` 的求值顺序 C 标准都不保证）。直到我们把它改写成非递归的小步执行版本，在 SimpleC 模型里明确写出每个栈帧（Stack Frame）里都必须保存一个当前执行位置的 PC（程序计数器）和返回地址，并在 GDB 中单步观测（`cinterp`）——你才算真正看透了状态机的迁移。
4. **什么是编译器与系统调用的边界（[ccompile](https://jyywiki.cn/OS/demos/intro/ccompile)）**：在 SimpleC 状态机上，只要程序在内部连续执行 `x++; x++;`，编译器为了优化，完全可以把它等价合并成 `x += 2;`。只要对任意输入产生的最终输出和终止行为与 C 形式语义等价，编译器就有权抹去一切“用不上”的计算（虽然传统编译器出于安全考虑通常“不能把冒泡排序优化成快排”——在今天 AI 时代或许已不再绝对）。但一旦遇到 `syscall`，一切优化戛然而止：**系统调用是编译器优化绝对不可逾越的边界**。就像你进手术室打了全麻，执行 `syscall` 的瞬间你对外部世界失去一切感知，等唤醒回来时，原本有的内存可能被回收、原本非法的地址可能被映射——控制流进入操作系统后，内核有权对你的进程做任何合法改造。
5. **从零启动计算机（[minimal](https://jyywiki.cn/OS/demos/intro/minimal)、[cpu-reset](https://jyywiki.cn/OS/demos/intro/cpu-reset)、[cih](https://jyywiki.cn/OS/demos/intro/cih)、[debug-firmware](https://jyywiki.cn/OS/demos/intro/debug-firmware)、[opensbi](https://jyywiki.cn/OS/demos/intro/opensbi)）**：有了状态机模型，我们从最精简的可执行文件 `Hello World` 开始，追溯系统真正的初始状态——**CPU Reset**。无论哪种架构，Reset 后的寄存器状态和指令序列白纸黑字写在手册里，计算机世界里没有任何魔法。我们用 AI 把著名的 CIH 病毒（陈盈豪于 1998 年编写，曾重创 Windows 9x）翻译成可读的 C 代码观察其感染与破坏；用 GDB 的 Watchpoint 和自定义的 `init.gdb` Hook 去调试 SeaBIOS 固件，亲眼见证它如何把带有 `0x55 0xaa` 魔数的磁盘前 512 字节搬进内存；也认识了 RISC-V 世界的引导固件 [OpenSBI](https://github.com/riscv-software-src/opensbi)。最终，固件加载操作系统，操作系统加载第一个应用程序，世界的控制权便完整交到了用户程序手里。
6. **最小“操作系统”（[os-minimal](https://jyywiki.cn/OS/demos/intro/os-minimal)）**：在学习之初，我们甚至不依赖任何外部库，只靠在 `CLAUDE.md`（参考如 [AGENTS.md](https://github.com/openclaw/openclaw/blob/main/AGENTS.md) 的规范，本例由 GPT-5.4 生成）中描述架构与设计思路，配合定制的 Skills/Subagents，让 Coding Agent 帮我们从零搭建出一个最小的操作系统，提前体验一把“一个人就是产品经理”的感觉。

### 3.2 虚拟化（Virtualization）：进程、地址空间与生态构建

*(参考时间: 00:41:18)*

操作系统最核心的第一部分——**虚拟化**，讲述的是“应用所看到的计算机世界究竟是如何被操作系统构建出来的”：

1. **进程与进程树（[crazy-os](https://jyywiki.cn/OS/demos/virtualization/crazy-os)、[proc-info](https://jyywiki.cn/OS/demos/virtualization/proc-info)、[pstree](https://jyywiki.cn/OS/demos/virtualization/pstree)、[fork-dfs](https://jyywiki.cn/OS/demos/virtualization/fork-dfs)、[fork-demo](https://jyywiki.cn/OS/demos/virtualization/fork-demo)、[execve-demo](https://jyywiki.cn/OS/demos/virtualization/execve-demo)、[exit-demo](https://jyywiki.cn/OS/demos/virtualization/exit-demo)）**：
   - 我们先自己用 `mini-rv32ima.h` 写了个模拟系统调用的 `crazy-os`，随后直接剖析 Linux 的进程状态机。系统经过漫长的启动流程走到只剩一个 `init` 进程的状态，此后全靠系统调用驱动分裂出一棵庞大的进程树（`pstree`）。
   - 如果父进程先终止，子进程会如何被托孤？利用 `fork()` 完整复制状态机快照的特性，我们甚至能直接用进程做并行的深度优先搜索（`fork-dfs`）。
   - 在 `fork-demo` 中，我们遵循“机器永远是对的”原则，通过 `strace` 追踪系统调用序列、用 `setbuf(3)` 与 `stdbuf(1)` 揭开了终端行缓冲与管道全缓冲导致 `./a.out` 和 `./a.out | wc -l` 输出行数不同的谜题。同时通过 `execve` 与 `execl` 的对比、以及 `exit` 与 `exit_group` 的手册分析，看到了 Linux 身上背负的“历史包袱”。

![虚拟化部分知识清单：进程、地址空间与系统调用](images/shot_00_41_25.avif)

2. **进程的地址空间（[pointers](https://jyywiki.cn/OS/demos/virtualization/pointers)、[addr-space](https://jyywiki.cn/OS/demos/virtualization/addr-space)、[mmap](https://jyywiki.cn/OS/demos/virtualization/mmap)、[knight](https://jyywiki.cn/OS/demos/virtualization/knight)）**：
   - 地址空间是进程最重要的资源。我们用 C 指针直接读取代码段、数据段、栈并验证 `main` 的机器码；构建了兼容 x86-64 与 arm64 的进程地址空间解析与反汇编工具；观察了匿名 `mmap` 如何实现大块内存的“延迟按需分配”（AddressSanitizer 的 Shadow Memory 正是如此，直到首次访问触发缺页异常才分配物理页）；并在实验里从零实现了 `malloc` 和 `free`。
   - 最有意思的是“金山游侠”（`knight`）：借由操作系统为调试器提供的机制，我们可以合法地去窥探并篡改另一个进程的内存，直接修改游戏里的金钱、经验或锁定生命值。
3. **一切皆文件与文件描述符（[filedesc](https://jyywiki.cn/OS/demos/virtualization/filedesc)、[pipe](https://jyywiki.cn/OS/demos/virtualization/pipe)、[testkit](https://jyywiki.cn/OS/demos/virtualization/testkit)、[tty](https://jyywiki.cn/OS/demos/virtualization/tty)、[signal](https://jyywiki.cn/OS/demos/virtualization/signal)）**：
   - 操作系统为了服务好应用程序，内部维护着琳琅满目的对象。在 UNIX 哲学“Everything is a file”下，`procfs` 暴露了进程状态，`sysfs` 甚至能让你直接控制硬件参数——记得那天我还专门带了一个显微镜来演示点亮树莓派上的 LED（虽然显微镜显示出了点小故障）。
   - 应用程序如何持有这些内核对象？Linux 用**文件描述符（File Descriptor）**，Windows 用**句柄（Handle）**——就像一扇门上的“门把手”，抓住了它，你就能用统一的接口操作普通文件、匿名/命名管道（`pipe`），甚至通过 `dup` 系列系统调用配合 `fork`/`execve` 实现跨进程的重定向与共享。
   - 围绕进程与终端，我们打造了轻量的自动化测试框架 `TestKit`（只需包含 `testkit.h`、链接 `testkit.c`，即可自动注册并运行单测/系统测）；用 AI 生成终端里的终端模拟器来彻底弄懂 `TTY`（Teletypewriter，我上课放 PPT 的彩色字符控制正是基于它）；并用 `signal` / `sigaction` 解释了为什么有些程序按 `Ctrl-C` 关不掉，以及如何在收到终止信号时从容清理现场。
4. **可执行文件、动态链接与“欺骗”进程（[musl-demos](https://jyywiki.cn/OS/demos/virtualization/musl-demos)、[fle](https://jyywiki.cn/OS/demos/virtualization/fle)、[shebang](https://jyywiki.cn/OS/demos/virtualization/shebang)、[bloat](https://jyywiki.cn/OS/demos/virtualization/bloat)、[wheel](https://jyywiki.cn/OS/demos/virtualization/wheel)）**：
   - 学会系统调用后，我们回头用 `musl-demos` 重新审视最简单的 C 程序，从汇编指令一路追进内核；自己设计了能做静态链接与加载的 Funny Little Executable（`fle`）；也看了沿用至今的 `#!`（Shebang）脚本启动机制。
   - 在 `bloat` 中，我们让 1000 个进程同时动态链接一个包含 10MB `nop` 的 `libbloat.so`，验证了只读代码段如何在进程间共享物理内存而不至于吃掉 10GB 内存。
   - 更具“可玩性”的是动态链接器的符号抢占机制（`LD_PRELOAD`）：我们可以在 `libc` 加载之前提前“占坑”，把 `open`、`read`、`malloc`、`free` 等库函数替换成自己的实现——这相当于在原有操作系统之上**又叠了一层自己模拟出来的“操作系统”**！借此我们实现了单机游戏神器“变速齿轮”（`wheel`）：拦截 `gettimeofday`、`usleep`、`alarm` 等所有时间相关调用，按 10 倍速推进虚拟时间，进程便会乖乖地以为时间流逝变快了十倍。
5. **真实世界的操作系统的诞生（[minix](https://jyywiki.cn/OS/demos/virtualization/minix)、[linux-minimal](https://jyywiki.cn/OS/demos/virtualization/linux-minimal)、[linux](https://jyywiki.cn/OS/demos/virtualization/linux)）**：
   - 我们回望了 Andrew Tanenbaum 的经典教学系统 [Minix](https://github.com/davidgiven/minix2)，并亲手构造了一个“只有一个文件”的最小 Linux 系统——内核加载 `initramfs` 后将控制权交给第一个用户态进程，最终通过 `pivot_root` 切换到 `systemd` 主导的现代 Linux 应用世界（内核启动参数可查阅官方 [kernel-parameters](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) 文档）。

### 3.3 并发（Concurrency）：打开多处理器的魔鬼盒子

*(参考时间: 00:47:47)*

虚拟化让我们把单机世界搭了起来，随后**并发**则把“一个进程”的内部彻底打开——同一个进程里，可以同时存在多个共享内存的执行流（线程）。在多处理器时代，为了让一个线程算出的数据只需几条指令的延迟就能立刻交付另一个线程使用，共享内存多线程是追求极致性能的必然选择。但正如我反复说的，这也**打开了一个魔鬼的盒子**。

事实上，**操作系统内核自己就是人类历史上最早的并发程序**：哪怕早期的用户进程全都是单线程的，只要一个进程通过 `syscall` 陷入内核，此时恰好时钟中断到达，另一段内核代码被激活并切换到另一个进程继续陷入内核——此时内核地址空间里就同时活跃着多个并发执行流。

![并发部分知识清单：多线程、同步原语与并发缺陷检测](images/shot_00_48_00.avif)

这一板块我们依次探讨了四个层次：

1. **线程模型与并发的诡异现象（[thread-lib](https://jyywiki.cn/OS/demos/concurrency/thread-lib)、[thread-examples](https://jyywiki.cn/OS/demos/concurrency/thread-examples)、[alipay](https://jyywiki.cn/OS/demos/concurrency/alipay)、[sum-mutexapi](https://jyywiki.cn/OS/demos/concurrency/sum-mutexapi)、[mem-model](https://jyywiki.cn/OS/demos/concurrency/mem-model)、[cli](https://jyywiki.cn/OS/demos/concurrency/cli)、[mosaic](https://jyywiki.cn/OS/demos/mosaic)）**：
   - 用极简线程库 `spawn`/`join` 验证线程共享内存且拥有独立栈空间；用“山寨支付宝”演示数据竞争（Data Race）如何让账户凭空多出花不完的钱（叠加 C/C++ 的 Undefined Behavior 后更是安全漏洞的重灾区）。
   - 更反直觉的是**宽松内存模型（Relaxed Memory Model）**：由于现代 CPU 的动态乱序执行与多级缓存，程序行为甚至比“每次选一个核走一步”的交替模型更狂野。而我们在用户态尝试调用关中断指令（`cli`）直接导致崩溃，理解了为什么不能轻易把“Stop the World”的权力交给普通进程。同时，我们用 Python 构造了状态机模型检查器 `mosaic`，以最简代码统一澄清了虚拟化、并发与持久化三大核心概念。
2. **互斥、原子指令与性能实证（[peterson](https://jyywiki.cn/OS/demos/concurrency/peterson)、[sum-spinlock](https://jyywiki.cn/OS/demos/concurrency/sum-spinlock)、[sum-experiment](https://jyywiki.cn/OS/demos/concurrency/sum-experiment)）**：
   - 见证了纯软件 load/store 实现的 Peterson 算法在宽松内存模型下的脆弱与低效；转向了硬件原子指令（内联汇编实现自旋锁，以及跨架构的 GCC `__atomic_compare_exchange_n` 内建函数，比如在 ARMv8.1 上启用相应编译选项可获得更优的硬件原子指令性能）；并通过控制变量实验（对比自旋锁、互斥锁和原子指令在 1/2/4/8/16 线程下的耗时，导出 CSV 并在 Jupyter Notebook 绘出带误差棒的曲线）用数据说话。
3. **同步原语与并发缺陷排查（[orchestra](https://jyywiki.cn/OS/demos/concurrency/orchestra)、[producer-consumer](https://jyywiki.cn/OS/demos/concurrency/producer-consumer)、[fish](https://jyywiki.cn/OS/demos/concurrency/fish)、[cgraph-mutex](https://jyywiki.cn/OS/demos/concurrency/cgraph-mutex)、[join-sem](https://jyywiki.cn/OS/demos/concurrency/join-sem)、[cgraph-sem](https://jyywiki.cn/OS/demos/concurrency/cgraph-sem)、[pc-sem](https://jyywiki.cn/OS/demos/concurrency/pc-sem)、[philosophers](https://jyywiki.cn/OS/demos/concurrency/philosophers)、[deadlock](https://jyywiki.cn/OS/demos/concurrency/deadlock)、[lockdep](https://jyywiki.cn/OS/demos/concurrency/lockdep)、[tsan](https://jyywiki.cn/OS/demos/concurrency/tsan)、[therac-25](https://jyywiki.cn/OS/demos/concurrency/therac-25)）**：
   - 从乐团指挥建立“happens-before”关系的直觉出发，提炼出解决一切同步问题的**万能条件变量范式**（并用打印 `<><_` / `><>_` 的“小鱼”问题检验），还对比了用互斥锁实现计算图的 UB 陷阱与信号量（Semaphore）的精巧解法（比如生产者-消费者问题中“空口袋与满口袋交换球”的模型，以及限制最多 4 人上桌的哲学家吃饭问题）。
   - 面对致命的并发 Bug，我们复现了 AA 死锁与 ABBA 死锁，用 `LD_PRELOAD` 拦截加锁构建锁依赖有向图实现动态死锁检测（`lockdep`），用 ThreadSanitizer（`tsan`）理解 happens-before race 检测的局限性，甚至通过完全 Vibe Coding 生成了一个交互式的 **Therac-25 医疗事故模拟器**——在 Content-as-Code 时代，从教学工具到 3D 打印教具都可以随时按需生成。
4. **现代并发形态与 AI 基础设施（[mandelbrot](https://jyywiki.cn/OS/demos/concurrency/mandelbrot)、[tls](https://jyywiki.cn/OS/demos/concurrency/tls)、[thread-cost](https://jyywiki.cn/OS/demos/concurrency/thread-cost)、[coroutine](https://jyywiki.cn/OS/demos/concurrency/coroutine)、[mandelbrot-go](https://jyywiki.cn/OS/demos/concurrency/mandelbrot-go)、[web](https://jyywiki.cn/OS/demos/concurrency/web)、[cpu-ilp](https://jyywiki.cn/OS/demos/concurrency/cpu-ilp)、[gl-shader](https://jyywiki.cn/OS/demos/concurrency/gl-shader)、[mandelbrot-cu](https://jyywiki.cn/OS/demos/concurrency/mandelbrot-cu)、[llm-request](https://jyywiki.cn/OS/demos/concurrency/llm-request)）**：
   - 顺着并发的脉络，我们的视野自然延伸到了当今的数据中心、高性能计算与 AI 基础设施：编译器支持的 Thread-Local Storage（TLS）、测量系统线程创建代价、完全在用户态切换的轻量级协程（有栈与无栈）、Go 语言的 Goroutine 与 `select`/`channel`、Web 事件驱动编程与前端现代化重构、在树莓派 2（Cortex-A7）上实测指令级并行（ILP）的 IPC、嵌入 OpenGL GLSL 着色器，以及在 GPU 上用 CUDA 一口气拉起成千上万轻量级线程渲染 Mandelbrot 分形。
   - 最终的落点是一行简单的 `requests` 调用（`llm-request`）：只要接入互联网，地球上任何角落的程序员都能直接请求 DeepSeek API 与智能体对话——短短数年间，全人类共享的全新 AI 基础设施已然建成。

### 3.4 持久化（Persistence）：I/O 设备与文件系统

*(参考时间: 00:50:45)*

搞定了算力和并发，操作系统的另一大支柱就是管理形形色色的 I/O 设备并实现数据**持久化**。

![持久化部分知识清单：设备驱动、块设备与文件系统](images/shot_00_50_45.avif)

1. **一切外设皆可编程（[gpio-led](https://jyywiki.cn/OS/demos/persistence/gpio-led)、[postscript](https://jyywiki.cn/OS/demos/persistence/postscript)、[launcher](https://jyywiki.cn/OS/demos/persistence/launcher)、[kvm](https://jyywiki.cn/OS/demos/persistence/kvm)、[webcam](https://jyywiki.cn/OS/demos/persistence/webcam)）**：
   - 从点灯（GPIO LED）到写一个 USB“核弹发射器”设备驱动程序（`launcher`），我们看到设备驱动的本质其实很朴素：设备暴露出一组状态/控制/数据寄存器，驱动则负责把操作系统的系统调用（比如 Linux 的 `struct file_operations`）翻译成设备能听懂的字节流。
   - 正因为“Everything is a file”，无论是 PostScript 打印语言设备、硬件虚拟化接口 `/dev/kvm`（运行代码直到触发 VM Exit），还是遵循 UVC 规范并通过 V4L2 暴露为 `/dev/videoX`、用 `ioctl` 配置参数并 `mmap` 取帧的摄像头（WebCam），都能无缝接入文件系统这同一套接口体系。
2. **存储介质、块设备与文件系统（[bio](https://jyywiki.cn/OS/demos/persistence/bio)、[globbing](https://jyywiki.cn/OS/demos/persistence/globbing)、[ggmaker](https://jyywiki.cn/OS/demos/persistence/ggmaker)、[watchdog](https://jyywiki.cn/OS/demos/persistence/watchdog)、[overlay](https://jyywiki.cn/OS/demos/persistence/overlay)、[lvm](https://jyywiki.cn/OS/demos/persistence/lvm)、[readfat](https://jyywiki.cn/OS/demos/persistence/readfat)、[ext4](https://jyywiki.cn/OS/demos/persistence/ext4)、[ccheck](https://jyywiki.cn/OS/demos/persistence/ccheck)、[mmds](https://jyywiki.cn/OS/demos/persistence/mmds)）**：
   - 在持久化专题上，我们的课程先从磁盘、NVMe SSD 以及古老的软盘（那个“存盘按钮”的吉祥物原型）讲起，展示比特是如何物理存储的；又用 `deepseek-v4-pro` 假装自己不懂内核机制，仅花费 ¥0.72 便让 Coding Agent 帮我们“打开”了 Linux Block I/O。
   - 一旦磁盘被抽象成按块读写的 **Block Device**，操作系统课瞬间就变回了一门**数据结构课**：如何在块设备上用 Append-only + Random Read 实现任意数据结构，并借助 Write-Ahead Log 等技巧确保崩溃一致性（Crash Consistency）？我们用 `mmap` 徒手解析了 FAT32 镜像（`readfat`），用 `debugfs` 透视并可视化 ext4 目录与符号链接的底层存储（`ext4`），用 `strace` 追踪落盘序列再交给 LLM 审计崩溃一致性（`ccheck`），甚至直接将定址分配器分配的内存数据结构映射到磁盘上（`mmds`）。
   - 更有趣的是，正因为文件和目录遵循统一的 API 契约，文件系统也可以被无限虚拟化与组合：我们可以用 [glob()](https://www.gnu.org/software/libc/manual/html_node/Calling-Glob.html) 与 [watchdog](https://github.com/gorakhargosh/watchdog)（底层基于 `inotify`/`FSEvents`）高效检索和监听文件——注意，Read、Write、Grep、Glob 再加上 Bash，正是今天 Coding Agent 的“核心五件套”！我们还能用 LVM 管理逻辑卷，用 OverlayFS 将多层目录叠在一起支撑起 Docker 容器生态，甚至用 FUSE 或符号链接构建出能玩文字冒险游戏的 `GalgameFS` 与 `Symlink Game`（`ggmaker`）——操作系统的机制给予了我们无限的创作空间。

### 3.5 贯穿全课的灵魂：抽象（Abstraction）与自底向上

*(参考时间: 00:53:20)*

把所有技术内容串联起来，你会发现在系统领域（Systems）里有一个不断重复出现的关键词：**抽象（Abstraction）**。

底层硬件是极其复杂且充满细节泥沼的——即便是经过抽象的 `ioctl` 接口依然繁琐无比。但一个优秀抽象的价值在于：**在绝大多数时候，它让上层应用程序只需面对一个无比干净的系统调用模型**。开发者不用每天操心硬盘磁头或硬件寄存器的琐事，人类的心智负担降低了，大语言模型编写系统软件的心智负担也同样降低了，Bug 随之减少，更好、更复杂的软件才得以诞生。

存储设备抽象、文件系统抽象、并发编程模型（从原生线程到 CUDA / Go 并发）……每一层抽象都在做同一件事：**屏蔽底层令人窒息的复杂度，同时尽可能把底层真正宝贵的能力暴露给上层使用**。但切记，做系统设计绝不能自顶向下（Top-down）拍脑袋臆想“我应该做一个什么抽象”，而必须**永远从应用程序的实际需求出发**：正因为知道程序员写并发一定会犯错，才倒逼出了更好的并发编程抽象。如果你能把上面这一整条技术脉络顺畅地串联下来，期末考试便完全不在话下。

```mermaid
graph TD
    Req["应用程序核心需求 (Application Needs)"] --> V["虚拟化 Virtualization<br/>进程树 / 地址空间 / 一切皆文件 (FD)"]
    Req --> C["并发 Concurrency<br/>共享内存多线程 / 同步互斥 / CUDA & Go"]
    Req --> P["持久化 Persistence<br/>设备驱动 / 块设备数据结构 / Crash Consistency"]
    V --> Abs["统一系统调用抽象层 (System Calls)<br/>屏蔽底层复杂性，释放硬件真实能力"]
    C --> Abs
    P --> Abs
```

---

## 第 4 章 回望过去：教与学、规律与时代浪潮

*(参考时间: 00:55:15)*

梳理完技术内容，我也想和大家聊一聊非技术层面的回顾——关于我这学期上课的感受，以及我们正置身其中的时代。

### 4.1 上操作系统课的意义：Teaching is a powerful tool to learn

*(参考时间: 00:55:15)*

今年已经是我第 9 年讲授《操作系统》了。每次站上讲台，我都抱着一个念头：**或许我以前所有的讲法和理解都是错的，今年能不能找到一个更好的切入方式？** 如果你对比我历年的课程，每年都会和前一年有所不同——可能极少数地方不小心“开倒车”退步了，但相当多的部分一定是在进步的。

我很喜欢物理学家理查德·费曼（Richard P. Feynman）的一段话：

> 在课堂上时，你可以思考一些已经很清楚的基本东西。这些知识是很有趣、令人愉快的，重温一遍又何妨？另一方面，有没有更好的介绍方式？有什么相关的新问题？你能不能赋予这些旧知识新生命？……学生问的问题，有时也能提供新的研究方向。他们经常提出一些我曾经思考过、但暂时放弃、却都是些意义很深远的问题，重新想想这些问题，看看能否有所突破，也很有意思。学生未必理解我想回答的方向，或者是我想思考的层次；但他们问我这个问题，却往往提醒了我相关的问题。单单靠自己，是不容易获得这种启示的。

**Teaching is a powerful tool to learn（以教促学）。** 在不断的重讲与追问中，确实总能碰撞出激动人心的新想法。比如去年，我们就因为课堂上产生的一个灵感做出了研究工作，并拿到了国际顶会的 Best Student Paper 奖。大家也可以期待一下我们研究团队的下一份工作——现在还不能剧透具体是什么，但等它正式发布时，你会惊喜地发现：“咦，这不就是 jyy 这学期在操作系统课上讲过的内容吗！”你可以在这学期的课程里清晰地找到它的影子。

![回望过去：Teaching is a powerful tool to learn 与费曼名言](images/shot_00_55_25.avif)

### 4.2 我们身处的时代：Scaling Law 从来都不是偶然

*(参考时间: 00:56:33)*

在这门课里，我其实穿插过不少“看似跑题（Off-topic）”的内容，是想帮大家看清我们正活在一个怎样剧烈变化的时代。许多看起来震惊世界的历史性突破，如果放到 **Scaling Law（规模化定律）** 的尺度下看，其实从来都不是偶然：

1. **1997 年，IBM “深蓝”（Deep Blue）击败国际象棋世界冠军加里·卡斯帕罗夫**：这并非突如其来的奇迹。从 1985 年前后开始，随着算力的增长，计算机国际象棋程序的等级分（Rating）就沿着一条极其稳定、几乎与摩尔定律完全同步的直线稳步攀升；后来深蓝项目投入了专用下棋电路与超级计算机算力，才在算法与硬件的叠加下迈上一个大台阶，击败了人类冠军。再后来，随着蒙特卡洛树搜索（MCTS）与深度神经网络（AlphaGo）的出现，AI 已经彻底统治了棋类世界。

![我们身处的时代：Deep Blue (1997) 与国际象棋算力 Scaling Law 曲线](images/shot_00_56_55.avif)

2. **1998 年，Google 的诞生不是偶然**：当你把历年存储密度画在时间轴上，你会看到另一条指数级增长的 Scaling 曲线——人们早就能够预见，终有一天单个系统将有能力存下整个互联网上的所有网页内容，搜索引擎的爆发只是时间问题。
3. **Intel (1968) 与 Nvidia (1993) 的崛起更不是偶然**：每当人类出现新的应用需求（哪怕一开始仅仅源于挑战国际象棋或玩游戏的兴趣），并且底层出现**指数级增长的 Scaling 曲线**时，就意味着世界（或至少某个行业）即将迎来翻天覆地的重构。当传统 CPU 的算力增长逼近极限时，绿色曲线代表的 GPU 接过了接力棒；而当人们发现 GPU 能够用来训练人工智能后，GPU 的 AI 算力（AI OPs）在对数坐标上划出了一条令人震撼的陡峭直线——在对数坐标里看起来像一条平平无奇的直线，背后却是恐怖的指数爆炸。
4. **OpenAI (2015) 与大语言模型同样不是偶然**：那篇著名的 Scaling Laws 论文揭示了一个惊人规律——最优训练所需的 Token 数量与模型参数量之间的比值并不是几万倍，而仅仅是几十倍。这意味着从信息论上讲，理想收敛状态下的大语言模型几乎把训练数据里的所有知识都“记”了下来。

![Intel、Nvidia 算力演进与 OpenAI 大模型 Scaling Law 曲线](images/shot_00_58_25.avif)

我展示这些图，是想向大家传递一个核心信念：**这个世界本质上是有规律的**。即便我们每个个体无法参透全部规律，但当你养成用 **First Principles（第一性原理）** 思考的习惯时，你就能在一个新生事物还处于萌芽状态时，敏锐地预见到未来将会发生什么。

### 4.3 接纳时代浪潮：从需求出发的 First Principles 与“什么是 Git”

*(参考时间: 01:00:05)*

在操作系统的技术课上，我真正想训练大家的，不是死记硬背一大堆操作系统术语和细节 Facts，而是**从需求出发去解构问题**的思维方式。

既然操作系统归根结底是为应用程序服务的，那么每次遇到一个问题，你只需要问自己三个问题：
1. 应用程序到底想要什么？
2. 操作系统能怎么给？
3. 操作系统给了这个能力之后，还有什么意想不到的用法？

当你带着这三个问题回头重看这学期的案例，你会发现每一个系统调用与机制都是自然推导出来的。比如“我希望运行一个可执行文件，且地址空间是分段的”，你就能自然推导出 ELF 文件这个数据结构里应该存什么；如果我再加一个需求“我希望多个进程能动态链接与加载共享库”，你又能顺着需求一步步把动态链接的机制还原出来。你真正需要记住的，只是那几个最关键的 **Key Ideas**，剩下的部分完全可以在需要时自己做一遍“Chain of Thought（思维链）”去重新设计一遍，再与现代操作系统的真实实现做对照，校准自己的思路。

我们拿一个我面试时常问的经典问题来举例——**“什么是 Git？”**

![面试经典问题“什么是 Git”：以 First Principles 推导版本控制数据结构](images/shot_01_03_25.avif)

回答这个问题，绝不是去记忆脑海里翻腾出一堆零碎的 `git` 命令，而是先问 Git 到底解决什么需求：多个开发者需要在本地开发、并相互同步代码的多版本历史。于是你只需要记住两个核心设计直觉：
- 相比于只存差异（Diff）导致检出某个版本必须从快照开始不断打 Patch 的 SVN，Git 选择直接做一个**管理文件系统快照的数据结构**；
- 它的本质非常干净：每次快照是一棵文件对象树（**Tree of Blobs**），而每次提交之间则构成一个有向无环图（**Commit DAG**）。

一旦把它抽象成这样一个数据结构，什么 `branch`、`stash` 乃至适合 Agent 并行开发的 `worktree`，全都可以顺理成章地从需求里“重新发明”出来。**你自己从需求推导并发明过一次的东西，就永远不会真正忘记；哪怕忘了，下次遇到需求时你依然能再发明一遍。**

这里也存在一个有趣的时代悖论：既然有了理念就不再需要像“老登”们那样靠死记硬背和肌肉记忆来敲命令，那在 AI 时代，我们到底该如何形成真正的理解？如果整个学期所有作业都直接丢给 AI 代写，就如同那个流传的段子所说——“老师用 AI 出题，学生用 AI 写作业，到头来唯一没有得到训练的只有学生自己”——那么到了考场（或真正需要你独立判断的时刻），你就会非常慌张。如何在减少无意义机械劳动的同时，依然狠下心来 Push 自己去建立深刻的概念模型，这是摆在每一位同学面前的个人选择。

---

## 第 5 章 走向未来：AGI 的迫近与我们的位置

*(参考时间: 01:06:22)*

聊完了过去和现在，最后一个问题是：**未来究竟会发生什么？**

### 5.1 AGI 的迫近：三维 Scaling Law

*(参考时间: 01:06:22)*

我一直有一个判断：**今天的传统大学和人类，其实都正处在一个非常危险的关口**——因为大语言模型的 Scaling Law 正在三个维度上同时发力，真实且冷酷地推进着 AGI（通用人工智能）的迫近：

![AGI 的迫近：Pre-training、Post-training 与 Test-time 三维 Scaling Law 图示](images/shot_01_06_38.avif)

1. **第一维：Pre-training Scaling（预训练规模化）**。GPT-4 时代已经证明，拥有越海量、越优质的语料和参数，基座模型的能力就越强。甚至有传闻 Anthropic 曾买下大量绝版实体书扫成语料喂给基座模型后将其销毁，好让竞争对手拿不到同样高质量的数据——这非常像大家上高中的阶段：把各科基础知识广泛地塞进脑子里，对世间万物都有一个浅浅的整体认知，蓄势待发。
2. **第二维：Post-training Scaling（后训练规模化）**。大家考入大学、选择专业进行定向微调，就如同模型的后训练阶段。OpenAI o1 与 Anthropic 在编程领域的惊人突破，正是因为他们很早发现**代码天然拥有极强的可验证反馈信号**（能不能编译、测试过不过）。这就好比有一位严厉的老师拿着尺子站在旁边，做错了立刻打手板，做对了立刻发奖励；只要存在明确客观的反馈信号，强化学习就能把基础模型的智力天花板再往上猛拉一截。
3. **第三维：Test-time Scaling（测试时计算规模化）**。这也是上限近乎无限、最令人敬畏的一维。就像中学老师教大家“做完题先快速回看检查一遍有没有低级失误”，推理模型通过拉长 Chain of Thought 进行反复自我检视与纠错。但其实我们甚至还没摸到 Test-time Scaling 的真正边际——就拿刚才课上“出期末考题”来说，如果我不只问 AI 一句“出套题”，而是写个脚本：先让 AI 列出《操作系统》的 100 个核心知识点，再针对这 100 个知识点逐一 `for each` 调用 `claude -p` 生成考题与剖析；甚至在解一道极难的数学题时，让程序遍历地球上人类做过的海量数学题库与题解，逐一试探“能否借鉴这道题的思路来破局”——你会发现**这个世界上根本没有新题**。

```mermaid
graph LR
    Pre["1. Pre-training Scaling<br/>海量高质量语料 & 参数 (类似高中通识)"] --> Post["2. Post-training Scaling<br/>代码 / 数学等强反馈强化微调 (类似大学专精)"]
    Post --> Test["3. Test-time Scaling<br/>长思维链推理 + 编程式遍历探索 (近乎无限上限)"]
    Test --> AGI["AGI 迫近"]
```

只要有足够好的 Pre-training 与 Post-training 基础，再配合算力支撑下的 Test-time Scaling，其能力上限几乎是无穷的。对我来说，有一点已经无比确定：**AGI 迟早要来**。

### 5.2 时代的终结与未来的开始：“老登统治的大学”与“坐牢式教学”的崩塌

*(参考时间: 01:10:43)*

如果 AGI 真的来了，你们该怎么办？说实话，再聪明的人类，单论做题和知识检索能比得过未来的 Claude 吗？

但我反而看到了另一种极其痛快的可能。随着我对 AGI 的到来愈发笃信，我也越来越坚定一个判断：**由“老登”们按传统方式统治的大学（乃至社会），很快就要完蛋了**。

试想一下：当每个年轻人都配上一个拥有极强 Test-time Scaling 能力的 Agent，彻底抹平了原本存在于你和“老登”之间的信息差与经验壁垒——而许多固步自封的“老登”根本不会用、也不屑于用这些新工具——这意味着你在任何专业领域都能比他们做得更好，甚至能当场把他们嘴里说的每一句话里的逻辑漏洞和事实错误挑出来逐条反驳。到那时，原有权力结构就会陷入彻底的失衡。

正因如此，我也坚信，那种令人窒息的**“坐牢”式服从性教学，终将在 Scaling Law 面前彻底崩塌**。回想我当年读书时是怎么“觉醒”的？不过是因为在网上了看了 MIT 等世界名校的公开课，突然惊叹：“原来课还可以讲得这么精彩！”而在不久的将来，你们甚至不需要再去苦苦搜寻那几位恰好讲得好的名师——AGI 本身就能根据你的认知习惯，量身定制出最适合你的教学路径，再也不用靠低效的服从性训练和死记硬背的考试去折磨人。

### 5.3 世界将会面临巨变：Genie 3 与 VibeOS 现场演示

*(参考时间: 01:12:28)*

在过去短短一年里，我们已经见证了太多彻底颠覆工作、生活与人机交互模式的惊艳产物。例如 Google DeepMind 发布的 [Genie 3](https://deepmind.google/models/genie/) 世界模型，已经能在演示中实时交互式生成可探索的虚拟世界——一旦 Demo 在技术路线上跑通，剩下的规模化普及就不再有本质困难。

既然这是一门《操作系统》课，在课程的最后，我想带大家看一个微软在 Microsoft Build 大会上展示的、极其疯狂的“操作系统”——**[VibeOS](https://www.bilibili.com/video/BV1kgEM6VEvL/)：世界上第一个 100% 由 AI 实时幻觉生成（Hallucinated）的操作系统**。

![课堂播放 Microsoft Build 演示视频：VibeOS（100% 由 AI 实时幻觉生成的操作系统）](images/shot_01_13_05.avif)

在播放的演示视频里，演讲者开玩笑地把人类历史从石器、语言、数学、计算一路铺垫下来，说道：最近大家总觉得“从人类写代码进化到 AI 写代码”已经翻天覆地了，但真正的远见者早已跨入了下一站——**完全没有任何代码的 VibeOS**：

- **真正的虚拟机启动**：它是一个实打实的 1.3 GB 大小的 VHDX 镜像文件（甚至没特意去压缩体积），可以直接在 Hyper-V 中高速启动，进入一个看起来像模像样的桌面系统。
- **没有一行代码的经典应用**：打开内置的记事本、计算器和 Internet Explorer 浏览器，神奇的事情发生了——**这些应用背后没有任何按钮控件、没有任何事件处理函数、没有任何人类编写或 AI 编写的业务逻辑代码**。界面上的一切，全是由大模型实时“幻觉”渲染出来的！在计算器里点下 `5 ÷ 3 =`，屏幕上竟真的算出了 `1.6`（严格来说是实时生成了对应的像素与 UI 响应）。
- **“一切皆 AI”的浏览器与动态创造**：以前大家上网总在怀疑“这个网页是不是 AI 写的？”在 VibeOS 里彻底没有这个烦恼，因为答案永远是 **Yes，全都是 AI**。在浏览器里搜“Scott Hanselman Wikipedia”，模型直接实时编造出整套谷歌搜索结果、维基页面甚至一张“非常正常”的 Scott 照片。甚至想找什么应用都可以现场搜、现场长出来：比如定制一本专门介绍微软技术大佬 Mark Russinovich 的经典电子百科《Encarta 98》，比如一个“无论你输什么命令都对你态度极其粗鲁的 Bash 终端”（输完指令它直接回复“你不知怎的冒犯了我”），再比如装着 Scott 个人财务数据的《Microsoft Money 95》、用 Copilot SDK 驱动的实时画图，甚至让模型在里面“套娃”嵌套运行一台 Altair 8080 终端模拟器，乃至一个顶着 Windows CE 按钮风格的 iOS 模拟器……

![VibeOS 实时运行计算器与浏览器：无任何底层代码、全由世界模型实时生成界面](images/shot_01_15_05.avif)

看着这样完全颠覆传统软件工程认知的画面，再回头想想我们今天这堂复习课的开头——我也是直接丢给 Coding Agent 一个网址就生成了一套考题，而整门《操作系统》课却以一个 **100% 幻觉生成、没有一行常规应用代码的 VibeOS** 收尾，底层依托的正是世界模型（World Model）的雏形。时代的大幕，真的已经换了天地。

### 5.4 在时代里找到自己的位置：拥抱我的变化，也拥抱你的变化

*(参考时间: 01:20:32)*

未来的世界会是什么样子，完全取决于大家的想象力。这门课上完，大家至少真切地看到了一个与过去截然不同的未来。接下来，我希望每个人都能认真思考：自己在这个剧变的未来里，究竟想站在一个怎样的位置。

首先，我自己也在拥抱变化——**在这里要恭喜大家，你们上到了绝版的真人线下《操作系统》课**。

从明年开始，我就不再以现在这种物理课堂的形式讲授《操作系统》了。其实说来有些好笑，我这门课在学校的教务系统里一直处于某种“非法状态”：明明与其他班共享同一个课程号，却单独出了一套完全不同的试卷和实验。现在终于有机会“合法化”了——我会把《操作系统》课正式交还给课程组。

但我不会让这门课消失，既然大家刚才已经见识了 VibeOS 的威力，我也想试着让这门《操作系统》课实现某种意义上的**“永生”**（The `"vibe-learning"` project）：我迈出的第一步，就是把全套课程内容全部做成代码（Content-as-Code）并公开开源（Public & Open Source）。未来它会持续迭代，无论每位同学喜欢哪种学习风格，你都可以直接让 AI 按照你最舒适的方式去重构、改写并教授它。

而在即将到来的 **2026–2027 秋季学期**，我会开设一门全新的课程。原本想直接叫“Vibe Coding”，但大家觉得这个词很快就会过时，于是我给它起了一个更正式、更严肃的名字——**《生成式软件工程》（Generative Software Engineering）**。届时我预计会全程采用一线的国产大模型，带大家一起去实现各种乍一听很疯狂、但做出来之后才发现其实并不需要多少复杂 Prompt 就能搞定的有趣系统，敬请大家期待。

![在时代里找到自己的位置：绝版的真人操作系统课与未来规划](images/shot_01_21_20.avif)

最后，我也希望大家去**拥抱你自己的变化**。

我非常理解各位同学今天来听复习课的现实诉求——想在期末多考几分，攒够绩点拿到一张**保研的船票**；拿到保研船票后，再换取下一张进入**互联网大厂**或**公务员系统**的船票。这些追求都无可厚非，但请记住：**那张船票，永远只是起点，绝不是终点**。

长久以来，我们的评价体系让人产生了一种错觉，仿佛只要自己“比别人稍微不菜一点”，确保身后有足够多的人垫背，就能够稳稳赢得这场人生游戏。但总有一天你会真正走进社会，突然惊觉“把身边人卷赢”并不能再保你安全——因为你面对的是在 **Pre-training、Post-training、Test-time** 三个维度上同时以指数级速度狂飙的大模型，摩尔定律依然在通过 GPU、TPU、NPU 源源不断地释放算力。

在这样一个版本答案飞速更迭的时代里，我希望每一位同学都能停下来想一想，自己最终究竟想在这个时代里安身立命于何处。你未必非要顺着潮流去当一个“算法哥”，也未必一定要去做 AI Infra；也许你内心真正热爱的是一个截然不同、甚至充满人文气息的领域。无论如何，去追求属于自己的梦想吧——记住，**你是“诚朴雄伟”的南大人，你完全可以不是草台班子的一部分！**

**知识或许总有边界，但你们的梦想，其实可以没有边界。**

---

## 附：官方参考与延伸阅读

### 课程各专题演示案例（Course Demos）

- **3.1 绪论（Introduction）**
  - 数字电路模拟器：<https://jyywiki.cn/OS/demos/intro/logisim>
  - nvboard（南京大学数字电路虚拟仿真板）：<https://github.com/NJU-ProjectN/nvboard>
  - RISC-V 处理器模拟器：<https://jyywiki.cn/OS/demos/intro/mini-rv32ima>
  - mini-rv32ima 原项目：<https://github.com/cnlohr/mini-rv32ima>
  - 汉诺塔（非递归状态机）：<https://jyywiki.cn/OS/demos/intro/hanoi-nr>
  - C 解释执行器：<https://jyywiki.cn/OS/demos/intro/cinterp>
  - 什么是编译器：<https://jyywiki.cn/OS/demos/intro/ccompile>
  - 最小可执行文件：<https://jyywiki.cn/OS/demos/intro/minimal>
  - 探索 CPU Reset：<https://jyywiki.cn/OS/demos/intro/cpu-reset>
  - CIH 病毒分析：<https://jyywiki.cn/OS/demos/intro/cih>
  - 调试 SeaBIOS 固件：<https://jyywiki.cn/OS/demos/intro/debug-firmware>
  - OpenSBI 演示：<https://jyywiki.cn/OS/demos/intro/opensbi>
  - OpenSBI 官方仓库：<https://github.com/riscv-software-src/opensbi>
  - 最小“操作系统”：<https://jyywiki.cn/OS/demos/intro/os-minimal>
  - Agent 工程规范参考（AGENTS.md）：<https://github.com/openclaw/openclaw/blob/main/AGENTS.md>

- **3.2 虚拟化（Virtualization）**
  - Crazy OS：<https://jyywiki.cn/OS/demos/virtualization/crazy-os>
  - 展示进程信息：<https://jyywiki.cn/OS/demos/virtualization/proc-info>
  - 创建一棵进程子树：<https://jyywiki.cn/OS/demos/virtualization/pstree>
  - fork-based DFS：<https://jyywiki.cn/OS/demos/virtualization/fork-dfs>
  - 理解 fork()：<https://jyywiki.cn/OS/demos/virtualization/fork-demo>
  - 理解 execve：<https://jyywiki.cn/OS/demos/virtualization/execve-demo>
  - 理解 exit：<https://jyywiki.cn/OS/demos/virtualization/exit-demo>
  - 重新理解指针：<https://jyywiki.cn/OS/demos/virtualization/pointers>
  - 探索进程地址空间：<https://jyywiki.cn/OS/demos/virtualization/addr-space>
  - mmap 系统调用：<https://jyywiki.cn/OS/demos/virtualization/mmap>
  - 金山游侠（进程内存修改）：<https://jyywiki.cn/OS/demos/virtualization/knight>
  - 文件描述符：<https://jyywiki.cn/OS/demos/virtualization/filedesc>
  - UNIX 管道：<https://jyywiki.cn/OS/demos/virtualization/pipe>
  - TestKit 测试框架：<https://jyywiki.cn/OS/demos/virtualization/testkit>
  - 理解终端：<https://jyywiki.cn/OS/demos/virtualization/tty>
  - 信号处理：<https://jyywiki.cn/OS/demos/virtualization/signal>
  - 调试“小程序”（musl-demos）：<https://jyywiki.cn/OS/demos/virtualization/musl-demos>
  - Funny Little Executable (FLE)：<https://jyywiki.cn/OS/demos/virtualization/fle>
  - Shebang：<https://jyywiki.cn/OS/demos/virtualization/shebang>
  - 动态链接库是进程间共享的吗？：<https://jyywiki.cn/OS/demos/virtualization/bloat>
  - 变速齿轮：<https://jyywiki.cn/OS/demos/virtualization/wheel>
  - Minix 演示：<https://jyywiki.cn/OS/demos/virtualization/minix>
  - Minix 1 and 2, Quick and Dirty editions：<https://github.com/davidgiven/minix2>
  - 最小 Linux：<https://jyywiki.cn/OS/demos/virtualization/linux-minimal>
  - Linux 内核命令行参数官方手册：<https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html>
  - Linux 启动与 pivot_root：<https://jyywiki.cn/OS/demos/virtualization/linux>

- **3.3 并发（Concurrency）**
  - 迷你线程库：<https://jyywiki.cn/OS/demos/concurrency/thread-lib>
  - 通过线程库理解线程行为：<https://jyywiki.cn/OS/demos/concurrency/thread-examples>
  - 山寨支付宝：<https://jyywiki.cn/OS/demos/concurrency/alipay>
  - 使用 mutex API 实现互斥：<https://jyywiki.cn/OS/demos/concurrency/sum-mutexapi>
  - 宽松内存模型：<https://jyywiki.cn/OS/demos/concurrency/mem-model>
  - 尝试关闭中断：<https://jyywiki.cn/OS/demos/concurrency/cli>
  - 操作系统模型和检查器（Mosaic）：<https://jyywiki.cn/OS/demos/mosaic>
  - Peterson 算法：<https://jyywiki.cn/OS/demos/concurrency/peterson>
  - 使用硬件原子指令实现互斥：<https://jyywiki.cn/OS/demos/concurrency/sum-spinlock>
  - 使用不同方式求和（对比实验）：<https://jyywiki.cn/OS/demos/concurrency/sum-experiment>
  - 实现乐团同步：<https://jyywiki.cn/OS/demos/concurrency/orchestra>
  - 生产者-消费者问题：<https://jyywiki.cn/OS/demos/concurrency/producer-consumer>
  - 奇怪的同步问题（小鱼）：<https://jyywiki.cn/OS/demos/concurrency/fish>
  - 使用互斥锁实现计算图：<https://jyywiki.cn/OS/demos/concurrency/cgraph-mutex>
  - 使用信号量实现线程 join：<https://jyywiki.cn/OS/demos/concurrency/join-sem>
  - 使用信号量实现计算图：<https://jyywiki.cn/OS/demos/concurrency/cgraph-sem>
  - 使用信号量实现生产者-消费者问题：<https://jyywiki.cn/OS/demos/concurrency/pc-sem>
  - 哲学家吃饭问题：<https://jyywiki.cn/OS/demos/concurrency/philosophers>
  - 死锁演示：<https://jyywiki.cn/OS/demos/concurrency/deadlock>
  - lockdep（动态死锁检测）：<https://jyywiki.cn/OS/demos/concurrency/lockdep>
  - ThreadSanitizer：<https://jyywiki.cn/OS/demos/concurrency/tsan>
  - Therac-25 模拟器：<https://jyywiki.cn/OS/demos/concurrency/therac-25>
  - 绘制 Mandelbrot Set：<https://jyywiki.cn/OS/demos/concurrency/mandelbrot>
  - Thread-local Storage：<https://jyywiki.cn/OS/demos/concurrency/tls>
  - 线程的代价：<https://jyywiki.cn/OS/demos/concurrency/thread-cost>
  - 轻量级线程的实现（协程）：<https://jyywiki.cn/OS/demos/concurrency/coroutine>
  - Mandelbrot-Go：<https://jyywiki.cn/OS/demos/concurrency/mandelbrot-go>
  - Web 和事件编程：<https://jyywiki.cn/OS/demos/concurrency/web>
  - 指令级并行 (ILP)：<https://jyywiki.cn/OS/demos/concurrency/cpu-ilp>
  - OpenGL Shader：<https://jyywiki.cn/OS/demos/concurrency/gl-shader>
  - CUDA 实现的 Mandelbrot Set：<https://jyywiki.cn/OS/demos/concurrency/mandelbrot-cu>
  - 一个 LLM Request：<https://jyywiki.cn/OS/demos/concurrency/llm-request>

- **3.4 持久化（Persistence）**
  - GPIO LED：<https://jyywiki.cn/OS/demos/persistence/gpio-led>
  - PostScript：<https://jyywiki.cn/OS/demos/persistence/postscript>
  - 一个设备驱动程序：<https://jyywiki.cn/OS/demos/persistence/launcher>
  - KVM Device：<https://jyywiki.cn/OS/demos/persistence/kvm>
  - WebCam：<https://jyywiki.cn/OS/demos/persistence/webcam>
  - 打开 Linux Block I/O：<https://jyywiki.cn/OS/demos/persistence/bio>
  - globbing：<https://jyywiki.cn/OS/demos/persistence/globbing>
  - GNU libc `glob()` 手册：<https://www.gnu.org/software/libc/manual/html_node/Calling-Glob.html>
  - Symlink Game：<https://jyywiki.cn/OS/demos/persistence/ggmaker>
  - watchdog 演示：<https://jyywiki.cn/OS/demos/persistence/watchdog>
  - Python watchdog 库：<https://github.com/gorakhargosh/watchdog>
  - OverlayFS：<https://jyywiki.cn/OS/demos/persistence/overlay>
  - Logic Volume Manager (LVM)：<https://jyywiki.cn/OS/demos/persistence/lvm>
  - readfat（解析 FAT32 镜像）：<https://jyywiki.cn/OS/demos/persistence/readfat>
  - Debug File Systems：<https://jyywiki.cn/OS/demos/persistence/ext4>
  - Crash Consistency Checker：<https://jyywiki.cn/OS/demos/persistence/ccheck>
  - Memory-mapped 数据结构：<https://jyywiki.cn/OS/demos/persistence/mmds>

### 未来技术演示与课程许可（第 5 章）

- **VibeOS**（the world’s first 100% hallucinated operating system @ Microsoft Build）：<https://www.bilibili.com/video/BV1kgEM6VEvL/>
- **Genie 3**（Google DeepMind 世界模型）：<https://deepmind.google/models/genie/>
- **课程知识共享许可协议**：[Creative Commons License: BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/)

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
