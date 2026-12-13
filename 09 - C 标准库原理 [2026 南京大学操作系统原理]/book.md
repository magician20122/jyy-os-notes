# 09 - C 标准库原理

- **课程**：南京大学《操作系统原理》（2026 春季学期）
- **讲师**：蒋炎岩 (jyy)
- **课程主页**：[https://jyywiki.cn/OS/2026/](https://jyywiki.cn/OS/2026/)
- **官方讲义**：[https://jyywiki.cn/OS/2026/lect9.md](https://jyywiki.cn/OS/2026/lect9.md)
- **原视频**：[https://www.bilibili.com/video/BV1GHXCBkEZf/](https://www.bilibili.com/video/BV1GHXCBkEZf/)
- **版权声明**：[CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/)，署名归南京大学蒋炎岩

## 目录

1. [课程回顾与实验导引](#1)
2. [C 语言完全体、抽象分层与标准库生态](#2-c)
3. [探索 `libc` 的三层封装](#3-libc)
4. [总结与核心洞见（Takeaways）](#4-takeaways)
5. [附：官方参考与延伸阅读](#_4)

## 1. 课程回顾与实验导引

### 1.1 M2 实验发布与 AI 时代的作业观

*(参考时间: 00:00:00)*

在正式进入 C 标准库（`libc`）的原理与实现之前，先说明一下课程实验 M2 的最新动态。M2 已经发布，并在 3 月 30 日更新过一次。部分同学在提交时遇到缺少环境变量的问题，原因在于此前 `Makefile` 中漏掉了一处 `include`。如果大家自己读一下 `Makefile`（或者直接让 AI 帮忙读一下），就能看到提交所需要的模块名与 `token` 配置：

```makefile
NAME := $(shell basename $(PWD))
export MODULE := M2
all: $(NAME)

include ../oslab.mk
include ../.shadow/oslab.mk
```

只需让 AI 帮你将收到的 `token` 填入正确位置，就可以顺利提交代码了。

![M2 实验 Makefile 与环境变量配置说明](images/shot_00_00_18.avif)

M2 的 Online Judge 也会在本周开放，不过在今天看来，Online Judge 本身对大家未必那么重要——你完全可以通过 **vibe coding** 自行构造各种测试用例，甚至课程后台的测试集本身也是通过 vibe coding 生成的。

在如今的 AI 时代，作业更多的是一种个人体验与自我训练：事实上，现在的 AI 已经能够很好地解决现实工程中的困难问题，而教学作业的难度远低于实际工程，因此让 AI 替代你完成所有作业在技术上已经毫无难度。把实验当作对自己的训练；如果你选择拒绝这种训练，那便需要自己承担考试时的后果。

### 1.2 复习：操作系统上的进程与 UNIX 对象生态

*(参考时间: 00:01:27)*

回顾过去几节课，我们一直在讨论“操作系统上的程序究竟是如何运行的”。我们从最极简（minimal）的、甚至连自己退出都做不到的汇编程序出发：程序只有一个 `_start` 入口函数，里面写一个死循环，借助 `as` 和 `ld` 工具链就能最终链接成一个可以在操作系统上真正跑起来的 `a.out`。

在这个运行模型里，有一个非常本质的结论：**一个汇编、C 或 Python 程序，只有寄存器和内存是可以通过普通指令不受监管地“随意访问”的；除此之外的所有功能，都必须通过系统调用（system call）实现。**

- **进程管理 API**：`fork`（复制进程状态）、`execve`（重置进程状态并加载新的可执行文件）、`exit`（销毁当前进程状态）。
- **内存管理 API**：`mmap`、`munmap`、`mprotect`（改变进程地址空间，向操作系统申请或调整原本不可访问的内存权限）。
- **访问对象 API**：`open`、`read`、`write`、`lseek`（读写操作系统暴露出的各类对象）。

![通过 /proc/[pid]/maps 与 /proc/[pid]/mem 观察进程内存空间](SCREENSHOT:00:02:55)

UNIX 世界为我们把一切尽可能抽象成了对象。比如当交互式 Shell（如 `fish`）的 PID 是 `6587` 时，查看 `/proc/6587/maps` 就能看到该进程实际的地址空间映射；而 `/proc/6587/mem` 看起来是一个普通文件（即一个字节序列对象），但它对应的正是这个进程的内存本身，因此只要对其读写，就可以实现内存修改（例如游戏修改器）乃至调试器。

操作系统课程历来难教，很大程度上是因为这些对象背后的琐碎细节极多。例如此前讨论的伪终端（pseudo-terminal，详见 `man 4 pts` 中的 master/slave 机制）、`/proc` 文件系统（`man 5 proc`），以及匿名管道（`man 7 pipe`）：不仅涉及文件描述符的腾挪，还包含 `O_NONBLOCK` 非阻塞选项、以及读写端关闭时向对端进程发送 `SIGPIPE` 信号等众多细节。在课堂有限的时间里，我们不可能把这些 IPC 细节事无巨细地全部展开；但在 AI 时代，UNIX 哲学与大模型结合出了一种极高效的学习方式：

```bash
man -P cat pts | claude Summarize.
```

直接用管道把整篇 `man` 手册丢给 AI 让它做总结；等它读完并输出总结后，整篇手册的内容和总结就已经留在了对话上下文里，接下来无论你想追问“伪终端是如何创建的”，还是让它给出伪代码或真实代码，都可以直接获得答案。jyy 在备课时甚至直接 vibe code 了一个小工具，把系统里五万多篇 `man` 手册以树状结构组织起来，支持随时检索与浏览——在 AI 前时代，你必须自己硬啃全部文档；而在今天，你只需要知道这个世界上有什么，并能用正确的方法快速提取出所需知识。

![用管道结合 AI 阅读并总结 UNIX 手册与树状手册浏览工具演示](images/shot_00_04_15.avif)

### 1.3 从系统调用到应用生态的入口

*(参考时间: 00:06:53)*

理论上说，光靠上述三类系统调用，我们就已经足够实现应用世界里的一切软件了。哪怕你想写一个浏览器（类似 `lynx` 这样的终端浏览器），本质上也无非是用系统调用（比如 `socket`）打开一个远端网络连接，取回 HTML 网页，然后用普通计算逻辑将其解析、渲染，再输出到终端（`tty`）上。

但实际的应用软件生态并不会直接裸建在这么底层的 API 上。如果每次打印一个字符串都要自己手写 `write` 系统调用、逐个字符或逐块管理缓冲区，编写任何稍微复杂一点的程序都会非常痛苦。于是人们在底层机制之上，通过复用与分层，一层一层垒出了开发者感到舒适的应用生态：

- **C + `libc`**：直接封装指令集计算与底层系统调用，构成整个应用生态的第一个入口；
- **C++ / Python**：在 C 与 `libc` 之上生长出面向对象的抽象与高级运行时；
- **现代生态**：Python、Java、JavaScript 之上又长出了移动端、Web 以及今天的 AI 世界（包括基于 CUDA C 的底层算子世界）。

这正是今天课程的主题：**C 标准库（`libc`）的原理与实现**。

---

## 2. C 语言完全体、抽象分层与标准库生态

### 2.1 回顾 SimpleC 与跨越语言边界（FFI）

*(参考时间: 00:09:13)*

要理解 `libc` 是怎么把汇编和系统调用接入 C 世界的，首先要回到我们之前定义过的 **SimpleC** 模型。任何复杂的 C 程序都可以改写成 SimpleC 的规范形式——赋值语句左边是变量，右边只包含至多一次操作，配合简单的条件分支与循环。SimpleC 的语法和语义（指针、数组、结构体、函数调用）几乎可以直译为汇编语言（无论是 x86、ARM 还是 RISC-V），无非就是寄存器腾挪、跳转和 `load`/`store` 内存访问。

然而，SimpleC 只覆盖了 C 语言中“纯粹计算”的部分，它**还不是 C 语言的“完全体”**。几乎所有严肃的编程语言在设计时都必须提供一种机制，叫做**跨语言调用（Foreign Function Interface, FFI）**。以 Python 为例，Python 自身语法里并没有“系统调用”这个概念，但它的标准库里却有 `mmap` 模块可以真正向操作系统申请内存映射；这是因为 CPython 解释器本身是用 C 实现的，可以通过 FFI 与 C/底层二进制代码互通。

对于作为系统底座的 C 语言来说，它的完全体就是 **SimpleC + FFI**，具体包含两种跨越边界的方式：

1. **与汇编实现的函数直接链接（依赖 ABI）**：汇编函数在目标文件里本质上就是一个符号。只要 C 声明了函数原型（例如 `void foo(int x, int y)`），而汇编代码严格遵守对应平台的 **ABI（Application Binary Interface）** 与 **调用约定（Calling Convention）**——例如在 x86-64 下约定第一个参数 `x` 在 `rdi`、第二个参数 `y` 在 `rsi`、返回地址在栈顶——两者就能无缝互相调用。`pipe`、`fork` 等系统调用封装最终往往就会落到这样的汇编实现上。
2. **使用内联汇编（Inline Assembly）**：除了用 `register asm` 把变量强制绑定到指定寄存器之外，C 编译器还允许在 C 代码内部直接嵌入一段汇编指令。例如下面这段不依赖任何标准库、直接通过 `syscall` 退出的 `_start` 函数：

```c
void _start() {
    __asm__("mov $60, %eax\n"  // syscall: exit
            "xor %edi, %edi\n" // status: 0
            "syscall");
}
```

![C 语言中使用内联汇编直接发起 exit 系统调用的示例](images/shot_00_13_30.avif)

需要注意，内联汇编里的代码会被编译器原封不动地交给汇编器。因此这段为 x86-64 编写的代码一旦拿到 ARM 机器上编译，汇编器会因为根本不认识这些指令而直接报错。

### 2.2 专题剖析：Inline Assembly Demystified

*(参考时间: 00:14:02)*

说到内联汇编（GCC Extended Asm），过去我们在操作系统课上曾要求同学手写一点点内联汇编，结果那是一段非常痛苦的体验。翻开 [GCC Extended Asm 官方手册](https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html)，你会看到一个极其古怪的嵌入式 DSL（领域特定语言），它的基本结构分成五段：

`Instructions : Outputs : Inputs : Clobbers : GotoLabels`

```c
int a = 7, b = 5, result;
__asm__ ("leal (%1,%1,4), %0" // result = a*5
    : "=r" (result)           // output operand
    : "r" (a));               // input operand
printf("%d * %d = %d\n", a, b, result);
```

![GCC Extended Asm 手册与内联汇编语法示例](images/shot_00_16_40.avif)

为什么这个语法会设计得如此别扭？其实源自早期编译器作者“想省事”的工程妥协：

1. **兼容 C 语法解析器（Parser）**：编译器作者希望允许程序员在 C 函数里嵌汇编，同时又不想大改 C 语言的 Parser。于是他干脆把汇编指令序列塞进一个**字符串字面量**里，再外包一对圆括号，让它在词法与语法上看起来完全像一个合法的 C 语句，而且能引用当前词法作用域（lexical scope）中的变量。
2. **模仿 `printf` 占位符的交互方式**：既然汇编指令写在字符串里，又要读取外面的 C 变量（如 `a`）、把结果写回 C 变量（如 `result`），怎么办？设计者便模仿 `printf` 的格式化字符串，用 `%0`、`%1` 按出现顺序编号绑定操作数——结果输出在前、输入在后，编号从 `%0` 开始，人眼读起来极易算错。如果某个变量既要读又要写，还得“拍脑袋”把约束里的 `"=r"` 改成 `"+r"`。
3. **与编译器优化器的危险博弈**：现代编译器会激进地做寄存器分配与优化，手头所有寄存器编译器都可以随时复用。而在内联汇编里，有些指令会隐式破坏特定寄存器（例如在 ARM64 上发起 `syscall` 必须使用 `x0`–`x5` 传参）。为了让编译优化器避开这些寄存器，语法里又打了一堆补丁（`Clobbers` 列表）。

更致命的是，**编译器对内联汇编字符串内部究竟写了什么完全不负责任**——你可以理解成它只是把那段字符串当成一块“豆腐块”或“钢板”，做完 `%0`/`%1` 替换后原样粘贴进汇编器里。编译器甚至不知道里面写的是哪套指令集、指令有哪些隐含副作用。如果你不小心漏写了一个被修改的寄存器（clobber），假设今天编译时编译器恰好没用那个寄存器，你的所有测试都会通过；等到明年编译器升级、开启了更激进的内联优化并恰好复用了那个寄存器，程序就会悄无声息地崩溃。即便是 Linux 内核里，也多次出现过这类内联汇编误用（misuse）。

```mermaid
graph LR
    A["C 源码与 lexical scope 变量"] --> B["Extended Asm 字符串模板 + 约束列表"]
    B --> C["编译器仅做占位符替换与寄存器分配（不解析指令语义）"]
    C --> D["拼接为纯文本汇编片段"]
    D --> E["汇编器（Assembler）检查指令合法性并生成机器码"]
    C -. "若漏写 Clobbers 副作用" .-> F["优化器升级后寄存器状态被静默破坏"]
```

关于这段语法，还有一段科研往事：2019 年的时候，我们研究组发现了很多内联汇编的误用案例，当时我正想写一篇名为《Inline Assembly Demystified》的论文，结果手慢了一步被别人抢先发表并拿了 Distinguished Paper Award（当然，我们组参与该工作的同学最后也顺利博士毕业了）。但令人感慨的是，到了 2026 年的 AI 时代，操作系统课已经完全不需要再去折磨大家手写这些繁琐语法了：你只要建立“内联汇编是一块按约束与上下文交互、经替换后直接交给汇编器的代码”这一正确心智模型，剩下所有冗杂细节，无论是依靠大模型经验还是让 AI 做强化学习 self-play 都能学会。当你在做矩阵乘法或向量点积需要针对特定 CPU 指令集做极致优化时，只需把需求告诉 AI 即可。

### 2.3 构建应用生态：组合、复用、分层与标准化的力量

*(参考时间: 00:23:10)*

拥有了 SimpleC 与 FFI，我们就有了构筑软件大厦的全部地基。回顾计算机系统的演进史，其实就是不断在抽象层之上累积新抽象层的历史：

- **1950s**：只有汇编语言与打孔卡，程序员被迫直接面对机器指令。
- **1970s**：用汇编语言写大型程序已经成了“行为艺术”。C、Pascal 与结构化程序设计（structured programming）兴起，UNIX 诞生，C 成为了最重要的系统生态入口——只要用 C 写程序，就能在 UNIX 上跑起来。（顺带一提，结构化程序设计思想在今天的 vibe coding 中其实“复活”了：先划分高层次抽象模块，再逐层细化 refine，这非常契合与 AI 协作。）
- **2010s**：C 语言在应用开发者眼里已经成了“古法编程”（虽然依然经久耐用），正如开汽车的人不再像修车师傅那样了解发动机结构，人们普遍转向 Python、Java、JavaScript。
- **2026**：连用高级语言手工一行行敲代码都成了“行为艺术”或“非遗技能”，自然语言本身变成了编程语言。

![软件抽象层历史演进与标准化生态](images/shot_00_23_45.avif)

但我们绝不能忘记，今天能够用自然语言顺畅编程，底座仍然是由 C、ISO C 与 POSIX 一层层撑起来的。这背后是**标准化的巨大力量**：

1. **ISO C（ISO/IEC 标准）**：规定了语言自身的语法语义以及基础标准库接口，带来了**稳定、可靠与世界最佳的可移植性**。在 JavaScript 或 Python 生态里，今天写好的项目到了明天可能因为某个依赖升级而崩溃，你让 AI 修一通，最后程序处于“能跑但已经失控”的状态；而符合 ISO C 标准写出来的程序（例如不假定 `int` 一定是 4 字节，因为某些小型设备上是 16-bit），不用担心编译器升级会破坏原有实现，同一份代码可以从超级计算机一直跑到只有 1KB 内存的智能手环或嵌入式设备上。
2. **POSIX C（`unistd.h` 等）**：在 ISO C 之上规定了进程、文件、管道等操作系统接口标准。今天几乎所有“能用”的操作系统——从 Linux、macOS 到 Android 和 OpenHarmony/鸿蒙——都自带 C 编译器并提供一定程度的 POSIX 兼容层，因此像 `busybox`、`toybox` 这样的核心命令行工具集几乎无需修改就能在各个系统上运行起来。

### 2.4 有请 AI 老师：为什么选择 `musl` 而不是 `glibc`？

*(参考时间: 00:29:46)*

2025 年我曾做过一个实验，让 AI 老师（当时的 `claude-sonnet-3.7`）帮我从零生成一个教学用的迷你 C 标准库（`minilibc`）。当时大模型各种翻车，连栈对齐都会写错，需要我手工去修——那时候我还有点庆幸，觉得自己作为教师好像还有点用。结果短短一年过去，到了 2026 年，面对同一项任务，大模型即便偶尔写错，也能自己编译运行、看到报错信息后自行修好并完整实现一个教学版 `libc`——真是“🤡 竟是我自己”，世界变化就是这么快。

![2025 与 2026 年 AI 实现 minilibc 的能力对比](images/shot_00_29_55.avif)

尽管 AI 已经能从头写出 `libc`，我们依然有必要解剖并调试一个真实的工业级 `libc`。在 Linux 上，系统默认的 C 标准库是 `glibc`。你当然可以安装 `glibc` 的调试符号去单步调试它（以前课程的“变态版本”确实带大家进 `glibc` 调过互斥锁），但这完全没有必要：`glibc` 带着极其沉重的历史包袱，为了兼容性和极限性能优化打了无数补丁与宏分支，新手阅读体验极差，反而会阻碍我们理解核心原理。

基本原则是“总有办法的”，只要你能问出正确的问题：问一下 AI“有没有比 `glibc` 更适合学习的 `libc` 实现”，它立刻就会给你推荐 **`musl`**（[musl.libc.org](https://musl.libc.org)）或者 Android 的 Bionic 等许可更友好、实现更干净的库。

去官网下载一份 `musl-1.2.6.tar.gz`（说到解压，以前课堂总爱讲那个经典笑话：“现在有一颗核弹 10 秒钟后爆炸，你必须手写出一条合法的 `tar` 命令把文件解压出来，否则核弹爆炸”——因为 `tar` 实在太古老，参数风格甚至早于 POSIX 的 `-` 规范；不过在今天问 AI 就能一秒解决）。我直接在 Claude Code 里（使用豆包模型）让它用 `-g3 -O1` 编译出一套带完整调试信息的 `musl-gcc`，一次搞定。

打开 `musl` 的源码目录，你会发现它的代码极其工整、抛弃了历史包袱并直接基于现代 Linux 系统调用实现。翻看 `ctype.h`、`stdio.h`，那些曾经显得神秘的概念其实朴素无比：比如 `fseek`/`lseek` 用到的 `SEEK_SET`、`SEEK_CUR`、`SEEK_END` 不过就是三个常量宏，`BUFSIZ`、`FILENAME_MAX`（4096）也都是直接定义出来的常数——**计算机世界里没有魔法**。

![musl libc 源码中 stdio.h 的宏定义与干净结构](images/shot_00_34_25.avif)

随后，我们可以用编译出来的 `musl-gcc` 加上 `-g3 -static` 静态编译本节课的一系列小程序（例如最简单的 `int main() { return 1; }`）。虽然静态链接后的文件体积比动态链接大一些，但它不仅远比静态链接 `glibc` 精简，而且保留了完整的 `libc` 源码级调试信息，让我们可以用 GDB 从第一条指令一路看穿程序、处理器与操作系统之间的全部交互。

![使用 musl-gcc -g3 -static 编译带调试信息的最小演示程序](images/shot_00_36_10.avif)

---

## 3. 探索 `libc` 的三层封装

站在操作系统的视角审视整套 C 标准库，它可以清晰地划分为三个层次的封装：

1. **指令集体系结构与计算的封装**（不依赖操作系统，即 Freestanding 环境）；
2. **系统调用的封装**（将 `fd`、进程控制、错误码抽象为统一的 C 接口）；
3. **进程运行环境的封装**（初始化 `environ`、解析栈上参数并接管从 `_start` 到 `exit` 的全生命周期）。

```mermaid
graph TD
    App["应用程序代码（main）"] --> CRT["进程运行环境封装（crt1.o / _start / __init_libc / environ）"]
    App --> SysWrap["系统调用封装（stdio FILE* / printf / exit / popen / perror）"]
    App --> Free["计算与体系结构封装（stdint / stdarg / string / math / setjmp）"]
    CRT --> ABI["System V ABI 初始进程栈"]
    SysWrap --> Syscall["Linux 系统调用（open / read / write / fork / exit）"]
    Free --> ISA["CPU 指令集与编译器协作（寄存器 / 栈 / 宏）"]
```

### 3.1 指令集体系结构和计算的封装

*(参考时间: 00:36:55)*

#### Freestanding 环境与平台相关定义

C 代码归根结底是翻译成机器指令在处理器上执行的。有些标准库函数（例如 `putchar`、`fopen`、`exit`）必须借助操作系统提供的文件描述符或系统调用才能完成任务，这叫做 **Hosted（宿主）环境**；而另一部分功能完全不依赖任何宿主操作系统（不需要 syscall），只要有编译器和处理器就能运行，这叫做 **[Freestanding（独立/无宿主）环境](https://en.cppreference.com/w/cpp/freestanding)**。正因如此，C 语言配合少量访问硬件的内联汇编，才能用来开发操作系统内核本身。

![cppreference 关于 Freestanding 与 Hosted 环境的文档](images/shot_00_38_10.avif)

在 Freestanding 环境中，第一类重要头文件解决的是**平台与机器字长差异**：

- `<stdint.h>` 与 `<inttypes.h>`：不同机器上 `int` 和 `long` 的字节数可能不同（比如 32 位机上 `long` 是 4 字节，64 位机上是 8 字节）。当我们需要精确位宽的类型（`int32_t`、`uint64_t`、`intptr_t`）并用 `printf` 打印它们时，究竟该写 `%d` 还是 `%ld`？`<inttypes.h>` 给出了可移植的格式宏 `PRId32`、`PRIu64`、`PRIdPTR`、`PRIuPTR`。用 `musl-gcc -E` 查看预处理后的展开结果，会看到它们展开后利用了 C 语言“相邻字符串常量自动拼接”的规则（如 `"%" "lu"` 拼成 `"%lu"`），各种语言机制正是这样环环相扣的。
- `<limits.h>` 与 `<float.h>`：给出当前平台下各类整数边界与浮点数精度特征常数。
- `<stddef.h>`：除了 `size_t`、`NULL` 等定义外，还包含一个非常有趣的宏 `offsetof(T, m)`，用来计算结构体 `T` 中成员 `m` 相对于结构体起始地址的字节偏移量。它的经典实现原理非常巧妙：把地址 `0` 强转为 `(T *)0`，取其成员地址 `&(((T *)0)->m)` 再转成整数。虽然写出了箭头访问成员，但外层的 `&` 取地址操作让它只做指针偏移计算而不会真正解引用 `0` 地址，因此在 C 语言里完全合法（当然现代编译器常会直接提供 builtin 实现）。

![使用 musl-gcc -E 展开 inttypes.h 格式宏的预处理结果](images/shot_00_40_35.avif)

#### 指令集语义与 ABI 相关的变参数解析：`<stdarg.h>`

C 语言里像 `printf` 这样支持任意数量参数的函数（`...`），依赖于 `<stdarg.h>` 提供的 `va_list`、`va_start`、`va_arg`、`va_end` 宏。

在古老的 32 位 x86 机器上，这个机制实现起来非常简单：因为当时的调用约定把所有函数参数都顺序压入栈中，你在内存里直接形成了一个连续的参数数组，只需取第一个固定参数的地址，就能按指针偏移顺藤摸瓜取出后面的所有参数。但在现代 64 位体系结构（如 x86-64、ARM64）下，前几个参数是通过寄存器（如 `rdi`、`rsi` 等）传递的，它们根本不在内存栈上！因此，`<stdarg.h>` 在现代 `libc` 中的实现必须由标准库与编译器深度协作，在检测到变参函数时生成特定指令将寄存器里的参数溢出保存到内存中，才能让这套宏正确遍历参数列表。

#### 那些“随手可以实现”的库函数与深水区

在 Freestanding 计算层之上，标准库还提供了大量不涉操作系统、适合当作编程练习的常用函数：

- `<string.h>`：`memcpy`、`memmove`、`strcpy` 等字符串与内存块搬运函数。
- `<stdlib.h>`：包括 `atoi`（字符串转整数）、`rand`/`srand`（本质上是一个确定性的伪随机数生成器 PRNG，只要传入相同的 `seed`，每次运行生成的序列完全一致），以及 `qsort`。看一眼 `qsort` 的函数签名：

```c
void qsort(void*, size_t, size_t, int (*)(const void*, const void*));
```

用过 C 语言 `qsort` 的同学都知道它有多难用——这其实是在难为 C 语言，作为一门“高级汇编语言”，C 缺乏泛型与闭包机制，为了在标准库里写出一个通用排序函数，只能强迫调用者传递 `void *` 指针、元素大小和比较函数指针，写出来的代码可读性远不如 C++ 或 Python。实际上在真实 C 工程里，如果你自己定义了一个 `struct element`，往往会选择更顺手的写法（或配合面向对象风格把操作附着在结构体上）。

- `<math.h>`：数学函数（`sin`、`cos` 等）看似简单，实则水很深。课堂上抛出了一个经典问题：**什么数满足 `!(a > a || a < a || a == a)`？** 在整数域和所有合法表示实数的范围内都不存在自己不等于自己的数，但 IEEE 754 浮点数标准专门定义了一个 **`NaN`（Not a Number）**。现场运行演示程序验证，对于 `NaN`，上述表达式的打印结果确实为 `1`。围绕数值表示的边界问题，大家还可以延伸阅读讲义推荐的量化与低精度浮点资料（[FP8: E4M3/E5M2](https://arxiv.org/pdf/2209.05433.pdf) 与 [Quantization](https://spectrum.ieee.org/number-representation)）。

#### `setjmp` / `longjmp`：跨越调用栈帧的长跳转

*(参考时间: 00:48:22)*

在指令集与计算的封装中，有一对极为特别、甚至**不需要任何系统调用**就能改变程序全局控制流的函数：`setjmp` 与 `longjmp`。

还记得课程一开始我们讲过的 SimpleC 模拟器（包括非递归版汉诺塔 Tower of Hanoi）的形式语义吗？程序运行时，调用栈上堆叠着一个个栈帧（stack frame），每个栈帧记录着自己的执行位置 `PC`：

```python
pc = stack[-1].PC
stack[-1].PC.next()
inst[pc].execute()
```

函数调用就是把新栈帧压栈，函数返回就是把栈顶栈帧弹出（pop）。而 `setjmp` 和 `longjmp` 对这套执行规则做了一个非常巧妙的“hack”：

```python
match inst[pc]:
    case "call setjmp":
        buf.depth = len(stack)
        buf.pc = stack[-1].PC
        stack[-1].retval = 0
    case "call longjmp":
        stack = stack[:buf.depth]
        stack[-1].PC = buf.pc
        stack[-1].retval = (x if x != 0 else 1)
    case _:
        inst[pc].execute()
```

![SimpleC 调用栈帧模型与 setjmp/longjmp 形式语义](images/shot_00_48_55.avif)

大家平时在写很长的 C 函数时，常常会在循环或分支里申请了多份内存/资源，为了避免中途 `return` 导致内存泄漏，C 语言有一种很地道的（idiomatic）写法是 `goto release;`——在函数结尾统一检查并释放资源。而 `longjmp` 就是一个**跨越任意多层函数的超级 `goto`**，`setjmp` 则相当于把“目的地标签”（栈的深度/位置、目标 `PC` 以及必要的寄存器现场）记录在 `jmp_buf` 缓冲区里。

打个生活中的比方：你在宿舍里先 `setjmp` 打个标记，然后去教学楼上课、去逸夫楼上课、再去食堂吃饭；吃完饭后一招 `longjmp`，不管你这期间走了多少层路径、干了多少件事，历史调用栈瞬间清零，直接瞬移回到宿舍标记点，并且还能捎带一个非零的返回值告诉当初的自己“我是跳转回来的”。

```mermaid
sequenceDiagram
    participant M as main()
    participant F as first()
    participant S as second()
    Note over M: 调用 setjmp(buf)，保存当前栈位置与 PC，初次返回 0
    M->>F: 正常调用 first()
    F->>S: 正常调用 second()
    Note over S: 此时调用栈深度为 3 层 (second -> first -> main)
    S-->>M: 调用 longjmp(buf, val) 截断栈帧并恢复寄存器与 PC
    Note over M: 回到 setjmp 处继续执行，此时返回 val (非 0)
```

纯靠 C 语言自身是无法知道底层有多少层调用栈并做跨帧跳转的，这需要标准库与编译器配合生成特定指令保存栈指针与非易失寄存器。现场通过 GDB 调试演示程序可以看到：第一次调用 `setjmp` 返回 `0`，程序顺次进入 `first` 和 `second`，此时执行 `bt` 可以清楚地看到 `second -> first -> main` 三层调用栈；而在 `second` 中单步执行 `longjmp` 后，控制流直接跳回到了 `main` 中 `setjmp` 返回的位置。后面的实验还会引导大家利用这对机制在用户态实现协程（coroutine）。

![GDB 调试 setjmp 与 longjmp：三层调用栈直接跳回 main](images/shot_00_54_15.avif)

---

### 3.2 系统调用的封装

*(参考时间: 00:55:46)*

跨出计算本身，程序需要和外部世界交互，这就进入了 `libc` 对操作系统系统调用的封装层。

#### 文件描述符与 Standard I/O（`<stdio.h>`）

你在学 C 语言基础时用过无数次的 `FILE *`（如 `fopen`、`fseek`、`ftell`、`feof`），其实与 UNIX 的文件描述符系统调用（`open`、`lseek`、`read`、`write`、`close`）有着几乎一一对应的关系——C 与 UNIX 的设计从一开始就是密不可分的。

借助 `musl` 干净的源码，我们可以用 GDB 直接检查 `stdout` 或普通 `FILE *` 背后的结构体 `struct _IO_FILE`。剥去多余细节，其中最核心的正是它持有的操作系统内核对象句柄——整数成员 `fd`（文件描述符），以及关联管道进程时的 `pipe_pid`：

- 一方面，它用这两个整数接入操作系统内核对象；
- 另一方面，它在用户态维护了**缓冲区指针**（这也是 `stdio` 能减少系统调用次数、提升 I/O 吞吐的关键），并且用 C 语言实现了**面向对象风格的函数指针表**（`read`、`write`、`seek`、`close`）。

这种面向对象设计的好处在于：`FILE *` 既可以对接操作系统里的真实文件或管道，也可以通过替换这组函数指针，对接一段纯内存里的字符串缓冲区——于是诸如 `sprintf` 这样的函数就能用同一套流式输出框架往内存里打印字符。

![musl libc 中 struct _IO_FILE 的源码实现（包含 fd、缓冲区与操作函数指针）](images/shot_00_57_05.avif)

#### `printf()` 家族的工程复用

顺着 `FILE *` 往下调试，你会发现整个 `printf` 家族（`printf`、`fprintf`、`sprintf`、`vprintf` 等）在工程上理应**没有任何代码克隆（code clones）**。无论你调用哪个入口，例如 `printf` 本质上就是把 `stdout` 传给 `vfprintf`：

```c
int vfprintf(FILE *, const char *, va_list);
```

在 `musl` 源码中，它们最终都会汇聚到同一个核心实现（如 `printf_core`）：用一个状态机循环从左到右扫描格式化字符串（format string），解析出 `%d`、`%s` 等格式说明符，再结合 `<stdarg.h>` 提供的 `va_list` 依次取出参数并写入目标 `FILE *`。这种消除重复的设计让整个标准库的维护复杂度大幅降低。

![GDB 中追踪 printf 到 vfprintf 与 va_list 的调用链](images/shot_00_59_50.avif)

#### 进程管理与进程协同

在进程生命周期管理与跨进程协作上，`libc` 封装了几个常用却常被忽略细节的 API：

1. **进程退出管理**：
   - `abort()`：并非“优雅退出”，而是向自己发送 `SIGABRT` 信号。我们熟悉的 `assert()` 断言失败时调用的就是 `abort()`，而非 `exit(1)`——因此在终端里观察被 `assert` 终止的进程返回值，看到的是被信号杀死的特殊状态码；如果系统配置允许，还会触发 **core dump**（核心转储，把进程内存保存到文件中以供调试；“core”一词正源自早期计算机的磁芯内存 Core Memory）。
   - `exit()`：执行正常退出流程，包括刷新（flush）所有 `stdio` 缓冲区，并依次执行通过 `atexit()` 注册的清理函数（exit handler）。很多同学做惯了 OJ 题，习惯“只管申请资源、从不管释放”，因为点下提交按钮后 OJ 会负责回收一切；但在真实系统里，如果你在 `/tmp` 下创建了大尺寸临时文件却不清理，工具被反复调用后很快就会占满磁盘空间，此时用 `atexit` 注册清理逻辑就是非常稳妥的实践。
2. **与其他进程协同**：
   - `system()`：背后会拉起一个 Shell 来执行你传入的命令字符串（比如急着清屏又懒得手写 ANSI escape code 时来一句 `system("clear")`）。它用起来很方便，但启动 Shell 的开销相对较重，且你无法直接精细截获命令的标准输出。
   - `popen()` / `pclose()`：启动子进程并通过管道与之通信，返回一个 `FILE *`。不过翻开手册就会看到这个 API 一个带历史包袱的明显缺陷：

> Since a pipe is by definition unidirectional, the type argument may specify only reading or writing, not both; the resulting stream is correspondingly read-only or write-only.

因为底层的 `pipe` 返回一读一写两个文件描述符，而 C 语言的 `FILE *` 结构体里只设计了一个 `fd`，如果强行同时返回两个 `FILE *` 会让接口丑陋不堪，设计者最终妥协成了单向管道（只能选 `"r"` 或 `"w"`）。相比之下，后来 Python 的 `subprocess.Popen` 就从容得多，可以同时接管标准输入、标准输出与标准错误。

#### 错误处理与国际化：`errno` 与 `perror`

*(参考时间: 01:06:16)*

所有系统调用都有可能失败。在每一个系统调用的 `man` 手册里，都有一个专门的 `ERRORS` 小节，详尽列出了失败时返回的错误码——比如 `fork` 可能返回 `EAGAIN`（暂时资源受限，稍后重试可能成功）或 `ENOMEM`（遇到 fork bomb 时内存不足）；而 `open` 的 `ERRORS` 列表则更长，包含 `EACCES`（权限拒绝）、`EEXIST`（配合 `O_CREAT` 时文件已存在）等几十种情况。

![man 手册中 fork 与 open 的 RETURN VALUE 及 ERRORS 错误码说明](images/shot_01_06_35.avif)

做 OJ 题时往往默认输入与环境永远合法，错由评测机接管；但在真实世界里，用户随时可能敲错文件名：

```bash
$ gcc nonexist.c
gcc: error: nonexist.c: No such file or directory
```

再做一个有趣的小实验，分别用默认环境和指定中文语言环境运行同一条 `ls` 命令：

```bash
$ ls nonexist
ls: cannot access 'nonexist': No such file or directory
$ LANGUAGE=zh_CN ls nonexist
ls: 无法访问 'nonexist': 没有那个文件或目录
```

![终端演示 LANGUAGE=zh_CN 环境变量改变 ls 的错误输出语言](images/shot_01_09_10.avif)

明明是同一个 `ls` 可执行文件，调用的是同一组底层系统调用（尝试 `open` 不存在的路径并失败），为什么输出提示语能自动切换中英文？**答案就在 `libc` 中。**

当系统调用失败返回 `-1` 时，底层会把具体错误原因存入线程局部的错误号 `errno`；随后工具程序调用 `libc` 提供的 `perror()`（以及同类函数 `err`/`error`）。`perror` 会先打印用户指定的前缀（如 `ls`），紧接着根据 `errno` 查表并读取当前进程的语言环境配置，输出本地化后的友好的系统错误信息。自己写命令行工具时养成检查返回值并调用 `perror` 的习惯，就能立刻“山寨”出同样专业且可移植的报错体验。

---

### 3.3 进程运行环境的封装（环境变量与 C Runtime）

*(参考时间: 01:12:05)*

#### 环境变量的继承与 `environ` 谜题

刚才的 `LANGUAGE=zh_CN` 演示引出了 `libc` 的第三层核心职责：封装进程运行环境。按照 `man 3 exec` 和 C 语言入口约定，一个程序的完整主函数签名其实是：

```c
int main(int argc, char *argv[], char *envp[]);
```

在最底层的 `execve` 系统调用里，调用者必须显式传入环境变量数组 `envp`；但在更高层的 `libc` 包装函数（如不带 `e` 后缀的 `execl`、`execvp`）中，UNIX 确立了一个影响深远的设计：**子进程默认继承父进程的环境变量**。只要用户在登录（`login`）时配置好了自己的语言环境变量，此后由 Shell 衍生出的整个进程树都会自动携带这份环境配置，所有工具自然呈现一致的语言行为——这也是 UNIX 在千锤百炼后收敛出的巧妙微设计（与进程树“托孤”机制一脉相承）。

除了 `main` 的第三个参数，`man 7 environ` 还告诉我们，`libc` 提供了一个名为 `environ` 的全局变量符号（类型应为 `char **`），里面存放着当前进程 `KEY=VALUE` 形式的全部环境变量。因为链接时只依赖符号名，你甚至可以在自己的测试代码里故意用别的类型声明 `environ` 并打印其地址 `&environ`（例如在某次运行中得到 `.bss` 段地址 `0x420108`）以及它的初始值。

但紧接着一个关键问题浮现了：**`environ` 这个全局变量到底是谁赋值的？**

我们来做一次严密的推理：

1. 根据 System V ABI，进程在 `execve` 加载后，命令行参数与环境变量字符串数组是由内核放在**进程初始栈**上的；
2. 由于存在地址空间随机化（ASLR）以及每次运行传入的参数/环境长度各异，内核把栈放在哪个虚拟地址上在编译链接期是完全不可知的；
3. 那么在进程刚启动的那一瞬间，处于静态数据区/BSS 段的 `environ` 变量里必然还是 `0`（`NULL`）——既然它不是编译器写死的，那在 `main()` 函数第一行执行之前偷偷把栈上 `envp` 地址填进 `environ` 的，**一定就是 `libc`！**

口说无凭，是时候请出我们的老朋友——GDB **watchpoint**（硬件观察点）来抓个现行。我们对 `&environ` 打上写观察点并运行程序，GDB 立刻在 `environ` 被修改的那一行停了下来：现场正是 `musl` 源码的 `__init_libc` 函数第一行：

```c
__environ = envp;
```

（虽然演示时源码路径小有波折，但调试信息清楚地指出了这个调用位置。）至此谜底彻底揭晓：计算机系统里依然没有任何魔法。

![使用 GDB watchpoint 捕获 musl 中 __init_libc 给 __environ 赋值的瞬间](images/shot_01_19_20.avif)

#### C Runtime（`crt1.o`）与程序完整生命周期

*(参考时间: 01:20:45)*

既然 `__init_libc` 是在 `main` 之前运行的，那么**谁又调用了 `__init_libc`？**

用 `readelf` 查看刚才静态编译出的 ELF 可执行文件头部，可以看到有一个 `Entry point address`（例如在演示的 ARM64 二进制上为 `0x400168`），这是链接器最终填入的程序真正入口。它指向的并不是 `main`，而是我们在第一节复习时提到的符号 **`_start`**。

`_start` 同样由 `libc` 提供，它就放在大家在编译链接日志里经常看到的 **`crt1.o`**（C Runtime，此外还有配合全局构造/析构的 `crtbegin.o`、`crtend.o`、`crtn.o`）中。翻开 `musl` 的 `crt1.c` 源码与汇编入口，整个程序从诞生到死亡的链路一览无余：

1. **System V ABI “Initial Process Stack”**：内核加载 ELF 并跳转到 `_start` 时，当时的栈指针 `sp`（`long *p`）正指向一片严格按 ABI 规范布局的初始栈内存：`p[0]` 是 `argc`，紧接着 `p + 1` 开始是 `argv` 指针数组（以 `NULL` 结尾），而再往后 `argv + argc + 1` 的位置正是环境变量数组 `envp`。
2. **`_start` 到 `__libc_start_main`**：一小段精简的汇编 `_start` 读取栈顶指针并对齐栈帧，调用 C 函数 `_start_c`，提取出 `argc`、`argv` 后转交控制权给 `__libc_start_main`。
3. **环境初始化与 `main` 执行**：`__libc_start_main` 调用 `__init_libc` 完成 `environ` 等运行时状态的初始化，随后在 `__libc_start_main_stage2` 中真正调用用户的 `main(argc, argv, envp)`。
4. **收尾与系统调用退出**：当 `main` 返回后，它的返回值直接被喂给 `exit(main(argc, argv, envp))`；`exit` 依次执行 `atexit` 注册的回调（`__funcs_on_exit`）、`__libc_exit_fini`、刷新 `stdio` 缓冲区，最后发起 `exit` / `exit_group` 系统调用，通知内核将当前进程彻底终结。

![crt1.c 源码与 System V ABI Initial Process Stack 对照](images/shot_01_21_10.avif)

![使用 readelf 查看 ELF 入口地址与 __libc_start_main_stage2 生命周期源码](images/shot_01_23_35.avif)

```mermaid
sequenceDiagram
    participant K as OS 内核 (execve)
    participant S as _start (crt1.o)
    participant L as __libc_start_main / __init_libc
    participant M as 用户 main()
    participant E as exit()
    K->>S: 按 System V ABI 布置初始栈 (argc, argv, envp) 并跳转至 ELF Entry
    S->>L: 提取 sp 指针定位 argc, argv，转交控制权
    Note over L: 计算 envp = argv + argc + 1，执行 __environ = envp
    L->>M: 调用 main(argc, argv, envp)
    M-->>E: main 返回 exit code，直接传入 exit()
    Note over E: 运行 atexit 回调、__libc_exit_fini、flush stdio 缓冲区
    E->>K: 发起 exit / exit_group 系统调用，进程终止
```

---

## 4. 总结与核心洞见（Takeaways）

*(参考时间: 01:23:58)*

从第一条指令 `_start` 到最后一条系统调用 `exit`，今天我们借由 `musl` libc 彻底拆穿了 C 语言程序在操作系统之上运行的“全部黑盒”。在硬件指令集、系统调用和语言 FFI 机制的基础之上，`libc` 通过三大支柱——**Freestanding 体系结构抽象、系统调用封装、C Runtime 运行环境**——为我们提供了开发跨平台应用程序的**“第一级抽象”**。

正是在这第一级抽象之上，人类才逐步构建起了今天看到的大千软件世界：C++（扩充了 C 标准库）、Java、Python、浏览器世界，乃至现代人工智能应用与底层算子生态。尽管以今天的眼光来看，C 语言在应用层开发中存在着诸多局限与安全隐患，但它至今仍然为“系统软件的第一级抽象”提供了一个不可替代的经典范本。课后建议大家在 AI 的帮助下，亲自去编译并调试 `musl` libc 中你感兴趣的函数，亲眼看一看那些习以为常的库函数在底层究竟是如何运转的。

---

## 附：官方参考与延伸阅读

以下资料整理自本讲官方讲义（[lect9.md](https://jyywiki.cn/OS/2026/lect9.md)）与课堂阅读建议：

- **第 2 章 · Inline Assembly 与标准库选型**：
  - GCC Extended Asm 官方文档：[Extended Asm (Using the GNU Compiler Collection)](https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html)
  - 轻量级现代 C 标准库实现：[musl libc](https://musl.libc.org)
  - 本讲课堂调试示例集：[musl-demos](https://jyywiki.cn/OS/demos/virtualization/musl-demos)
- **第 3.1 节 · Freestanding 环境与计算封装**：
  - Freestanding 与 Hosted 环境规范（cppreference）：[Freestanding and hosted implementations](https://en.cppreference.com/w/cpp/freestanding)
  - 平台与类型定义参考手册：[`<stddef.h>`](https://cplusplus.com/reference/cstddef/)、[`<float.h>`](https://cplusplus.com/reference/cfloat/)、[`<limits.h>`](https://cplusplus.com/reference/climits/)、[`<inttypes.h>`](https://cplusplus.com/reference/cinttypes/)、[`<stdint.h>`](https://cplusplus.com/reference/cstdint/)
  - 变参数与基础计算库手册：[`<stdarg.h>`](https://cplusplus.com/reference/cstdarg/)、[`<string.h>`](https://cplusplus.com/reference/cstring/)、[`<stdlib.h>`](https://cplusplus.com/reference/cstdlib/)、[`<math.h>`](https://cplusplus.com/reference/cmath/)
  - 浮点数与低精度数值表示延伸阅读：[FP8 Formats for Deep Learning (E4M3/E5M2)](https://arxiv.org/pdf/2209.05433.pdf)、[Quantization — Number Representation (IEEE Spectrum)](https://spectrum.ieee.org/number-representation)
- **第 3.2 节 · 系统调用封装**：
  - 标准 I/O 库手册：[`<stdio.h>`](https://www.cplusplus.com/reference/cstdio/)
- **第 4 章 · C 语言本质反思与课后阅读**：
  - David Chisnall, [*C Is Not a Low-level Language*](https://dl.acm.org/doi/pdf/10.1145/3209212) (ACM Queue / Communications of the ACM, 2018)
  - Aria Beingessner, [*C Isn't A Programming Language Anymore*](https://gankra.github.io/blah/c-isnt-a-language/)
  - 课后实践：在 AI 的帮助下调试 `musl` libc 中你感兴趣的函数。

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
