# 11 - 链接和加载

> - **课程**：南京大学《操作系统原理》2026 春季学期
> - **讲师**：蒋炎岩 (jyy)
> - **课程主页**：[https://jyywiki.cn/OS/2026/](https://jyywiki.cn/OS/2026/)
> - **官方讲义**：[https://jyywiki.cn/OS/2026/lect11.md](https://jyywiki.cn/OS/2026/lect11.md)
> - **原视频**：[https://www.bilibili.com/video/BV1CoDzB5Eey/](https://www.bilibili.com/video/BV1CoDzB5Eey/)
> - **版权声明**：本讲内容基于课程讲义与课堂录像整理，遵循 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 许可协议，署名归南京大学蒋炎岩。

## 目录

1. [引言：从系统调用到链接和加载](#_2)
2. [静态链接和加载](#1)
3. [动态链接和加载](#2)
4. [核心要点总结](#_3)
5. [附：官方参考与延伸阅读](#_4)

## 引言：从系统调用到链接和加载

*(参考时间: 00:00:00)*

在过去几周的课程里，我们一直在讨论一个核心主线：操作系统如何通过**系统调用（System Call）**这一接口，在上面一层一层地构建出各种各样的应用程序。从最底层的 `libc` 到一个完整的用户态程序，我们最早从最小化的汇编程序 `minimal.S` 出发——直接写一段机器指令序列，通过系统调用访问操作系统；随后又学习了 `fork`、`execve`、`mmap` 等核心系统调用，并结合实验课探索如何在用户空间利用它们实现各式各样的功能。

今天我们将把视角转向一个稍微不同、但同样完全建立在系统调用之上的核心机制——**链接和加载（Linking and Loading）**。（课堂上同时提到实验 M3 已经发布，大家可以在课程主页上查看。）

## 1. 静态链接和加载

### 1.1 复习：什么是可执行文件？

*(参考时间: 00:00:49)*

谈到链接和加载，我们首先面对的对象就是**可执行文件（Executable File）**。在终端里用 `file` 命令查看 `/bin/ls` 或自己编译出的 `a.out`，系统通常会告诉你：这是一个 ELF 64-bit 可执行文件（课堂演示环境为 ARM 架构，同学们的电脑大多是 x86-64）。

到底什么是可执行文件？在学操作系统之前，大家对它的朴素认知大概是“那个双击就能弹出 Steam 或启动《原神》窗口的东西”。但学了操作系统之后，你对可执行文件的理解应该发生本质的变化：

![可执行文件认知的转变](images/shot_00_01_20.avif)

1. **它是操作系统里的一个普通对象（文件）**：既然 `file` 能读取 `/bin/ls`，`cat /bin/ls` 也同样能把它的二进制内容直接输出到终端上。
2. **它是一个字节序列**：用 `hexdump` 查看 `/bin/ls`，你会看到文件头部写着 `7f 45 4c 46`——这就是 `\x7fELF` 的十六进制表示（小端序下字节序排列在显示时需要注意对应关系）。既然是普通文件，原则上你甚至可以用任何文本编辑器打开它，在乱码之中确实能看到 `ELF` 这三个字母。对人类而言直接手改二进制文件当然极其困难，但对大语言模型来说，操纵这类结构化字节其实已经力所能及。
3. **更精确的定义：它是描述进程初始内存布局的数据结构**。为什么“可执行文件”能够执行？真正执行的是进程。第一个进程 `init` 通过 `fork` 创建子进程，再通过 `execve(pathname, argv, envp)` 去执行另一个程序。`execve` 手册页面的标题就叫 *execute program*，它的第一个参数 `pathname` 就是可执行文件的路径。执行时，操作系统首先根据 System V ABI 构造好进程的初始栈（Initial Process Stack，由 `SP` 指向，包含 `argc`、`argv`、`envp` 等），而其余的初始状态——哪里是代码、哪里是数据、各自的访问权限是什么——全都由这个可执行文件来描述。

![使用 hexdump 查看二进制文件头部的 ELF 魔数](images/shot_00_02_05.avif)

### 1.2 真正的可执行文件：从 `a.out` 到 ELF

*(参考时间: 00:03:55)*

如果我们回溯历史，在学习《计算机系统基础》时大家最早接触的经典格式原型，往往类似于早期 UNIX 的 **`a.out`**（全称 *assembler output*，这里的 `a` 并非随意取自字母表，而是代表汇编器输出）。它的核心头部结构 `struct exec` 非常简洁：

```c
struct exec {
    uint32_t  a_midmag;  // Machine ID & Magic
    uint32_t  a_text;    // Text segment size
    uint32_t  a_data;    // Data segment size
    uint32_t  a_bss;     // BSS segment size
    uint32_t  a_syms;    // Symbol table size
    uint32_t  a_entry;   // Entry point
    uint32_t  a_trsize;  // Text reloc table size
    uint32_t  a_drsize;  // Data reloc table size
};
```

如今面对这样一份英文手册，我们再也不用像过去那样对着长篇大论硬啃。我们可以直接把手册网页保存下来交给 AI 做摘要，并在此基础上持续追问。比如追问“这个格式是否支持链接（linking）？”，借助已经读入上下文的手册和字段定义（如 `a_syms` 符号表大小、`a_trsize` 代码重定位表大小、`a_drsize` 数据重定位表大小），大模型就能给出准确且几乎没有幻觉的回答：它明确支持静态链接。甚至让它顺手写一个 `a.out` 的链接器和加载器，也不过是一句话的事。

![UNIX a.out 的 struct exec 结构体与 AI 辅助查阅手册](images/shot_00_05_35.avif)

仔细观察 `struct exec` 就能体会到一个规律：**所有人造物中，复杂的东西都是从简单演变过来的**。在现代的 ELF 中，用 `readelf -a` 可以看到许多 `PT_LOAD` 程序头（Program Header），每个段都会明确写清楚要加载到内存的哪个偏移地址。但早期的 `a.out` 里甚至连 `offset` 字段都没有！它的 `.text` 代码段应该加载到内存的哪个位置，完全是由平台和 ABI 相关的常数硬编码在操作系统内核里的。正因为它太简单，不支持动态链接、调试信息、细粒度内存对齐、Thread-Local Storage（线程局部存储）等无穷无尽的新需求，人们才一步步演化出了今天的 **ELF** 格式。

### 1.3 被《计算机系统基础》支配的恐惧：为什么 ELF 这么难？

*(参考时间: 00:06:56)*

一提到 ELF，很多同学就会想起被《计算机系统基础》期末复习支配的恐惧。它的官方规范是 **System V ABI**：其中 Section 3.4 *Process Initialization* 规定了进程的初始状态（例如 Figure 3.9 展示的初始进程栈布局），Section 4 *Object Files* 则详细规定了目标文件格式。

![System V ABI 手册中的初始进程栈与目标文件规范](images/shot_00_07_20.avif)

这本手册极其难读，每一页都充斥着密密麻麻的细节，当年上课看上一眼就让人想关掉。期末复习时大家更是苦不堪言——课程组曾专门做过调研，同学普遍表示“吐了”，甚至觉得“连 CSAPP 这一章都讲得不怎么样”。其实不只是学生在吐血，任课老师也在吐血：老师 A 反馈“第一次打开 PPT 真的有点吐血的感觉”，老师 B 坦言“根本讲不完，估计听懂的人也不多”，而我自己现在的感受是：“太好了，再也不用教了。”

大家在吐血的时候，有没有反过来问自己一个问题：**为什么 ELF 学起来这么难？难道没有别的办法吗？**

根本原因在于，**ELF 是为机器效率设计的，而非为人类阅读设计的**。它要高效、紧凑地描述进程初始状态以及链接、调试信息，结果导致整个文件结构充满了机器友好的设计：

1. **信息“身首异处”与大量的偏移量（offset）**：在课堂演示中，如果我们打开一个带符号表的可执行文件（例如自己编译的 `a.out`），可以看到里面确实存着 `_start`、`crt1.o`、`__libc_start_main` 等字符串。但在 ELF 文件里，引用一个符号名时并不会把字符串直接内联在旁边，而是只记录一个 `offset`（比如“在文件头偏移 4587 字节的位置”），然后通过这个偏移索引到字符串表里去找。用 `readelf -a` 查看时，满屏幕都是这样的 offset，而人脑是不擅长在脑子里做十六进制偏移量跳转的。讲着讲着什么 Program Header、什么 `PT_LOAD` 的 offset 是多少，学生的注意力很快就会涣散。
2. **紧凑的位域（bitfield）与交叉引用**：比如代码段“可读、可执行、不可写”，数据段“可读、可写、不可执行”，这些属性在文件里全部被编码成紧凑的 bitfield。机器处理起来只需要做个指针偏移和位运算，极为高效；但人类偏偏倾向于**“信息立即可见”的平坦结构**，必须经过一层翻译才能看懂。

![使用 readelf -a 查看 ELF 文件中的大量偏移量与位域](images/shot_00_11_30.avif)

### 1.4 Funny Little Executable (FLE)

*(参考时间: 00:12:40)*

基于上述痛点，我每年上课都会萌生一个“疯狂的想法”：

> **ELF 不过是一个“描述”**——它记录了基本信息（版本、体系结构等）、内存布局（哪些部分是什么数据、权限如何）以及其他信息（调试信息、符号表、重定位条目）。而**我们总是可以在等价的描述形式之间进行转换**。

这其实也是我在整门课程里一以贯之的方法论：当年讲递归与非递归汉诺塔时，我们可以把程序状态直接可视化成图形；讲管道时，可以通过读取 `/proc/[pid]/fd` 把文本形式的文件描述符关系转化为图形形式，让隐藏在黑盒里的状态对肉眼立即可见。

而在今天，**Intelligence is cheap（智能变得很便宜）**。只要你知道等价转换这件事可行，AI 就能帮你把最繁琐的工具写出来：

1. **Step 1**：把难懂的 ELF 转成一种“容易阅读”的格式；
2. **Step 2**：实现一个加载器（甚至链接器）去处理这个可读格式——反正现在可以 Vibe Coding，麻烦的工程实现交给 AI 搞定就行。

于是这几年我一直在改进一个叫 **Funny Little Executable (FLE)** 的项目。在 2025 年的版本中，我直接用 JSON（外加一点点 Emoji 提升视觉专注度）来定义可执行文件格式：不再需要什么 `\x7fELF` 魔数，而是明明白白写上这是一个 `.exe` 文件、有哪些导出符号（比如 `_start` 在第几个字节位置）、哪些位置需要改写、对应的机器指令字节是什么，并且我还配套实现了复用 `gcc`/`ld` 的编译器工具链、链接器和加载器，能够把 C 语言连同简版 `libc` 一起编译、链接成 FLE 并加载执行（由于当时是为 x86 设计的，课堂的 ARM 环境里直接展示代码与格式结构）。

![Funny Little Executable (FLE) 的 JSON 可读二进制格式](images/shot_00_15_20.avif)

不过在做这个项目时，我心里既感到兴奋，又有一点怅然若失：我过去花了很多年心血、自以为很有创意的教学可视化努力，如今只需要向 AI 说清设计思路，给出一条像样的 Prompt，很快就能实现出来——**“聪明”的努力似乎只值一句 Prompt**。

更进一步，如果让我今天重新做一次 **Funny Little Executable 2.0**，我甚至不用 JSON 了，我会选择 **Markdown-based** 的格式，把“人类可读”推向极致。课前我跟 AI 对话了一下，它很快给出了这样一个设计：

    # ELF [class=64 endian=le osabi=sysv machine=x86_64 type=ET_DYN pie=true entry=_start]
    ## PT_LOAD [flags=R|X align=0x1000]
    ### .text [type=PROGBITS flags=A|X align=16]
    _start:
        48 c7 c0 01 00 00 00             # mov rax,1   ; sys_write
        48 c7 c7 01 00 00 00             # mov rdi,1   ; fd=1
        48 8d 35 {pcrel32: msg - . - 4}  # lea rsi,[rip+msg]
        48 c7 c2 {u32: msg_end - msg}    # mov rdx,len
        0f 05                            # syscall

        48 c7 c0 3c 00 00 00             # mov rax,60  ; sys_exit
        48 31 ff                         # xor rdi,rdi
        0f 05                            # syscall
    ## PT_LOAD [flags=R align=0x1000]
    ### .rodata [type=PROGBITS flags=A|R align=16]
    _msg:
        48 65 6c 6c 6f 2c 20 4d 44 21 0a # "Hello, MD!\n"

![Funny Little Executable 2.0：基于 Markdown 的可读 ELF 格式设计](images/shot_00_18_45.avif)

你看，当把所有属性以扁平、内联的方式写出来之后，过去最让人头晕的“重定位（Relocation）”瞬间变得一目了然：

- 过去背什么 `R_X86_64_PC32`，考完就忘；现在看到 `48 8d 35 {pcrel32: msg - . - 4}`，你立刻就知道：这条指令后面空出了 4 个字节（`00 00 00 00`），需要填一个 32 位小端序的相对偏移整数。在汇编与单独编译阶段（比如在 `main.c` 中调用外部声明的 `foo()`），编译器还不知道 `foo` 或 `msg` 最终会在哪里，于是先留出 4 个字节的零；
- 等到**链接**阶段，所有符号都被安排好了具体位置，链接器只需算出 `msg - . - 4` 或 `msg_end - msg` 的具体数值，填进那 4 个字节的空位里（如果从头到尾都没找到某个符号的定义，链接器就会报错找不到 symbol）。这就是**链接**的本质；
- 而所谓**加载**，也不过是按照字面意思，通过 `mmap` 系统调用把各个 `PT_LOAD` 段按指定的读写执行权限（`R|X`、`R` 等）搬到内存里，然后跳转执行。

其实，这甚至不局限于 JSON 或 Markdown。如果你不喜欢文本，只喜欢图形，完全可以让 AI 把 `.o` 和 `a.out` 翻译成 **SVG 矢量图**，把两个画布拼起来完成链接，再用加载器把 SVG 映射进内存执行——只要你的思维足够开阔，描述形式可以千变万化。

### 1.5 教学反思与“我是人奸”

*(参考时间: 00:23:44)*

这引出了一个更深层的反思：**在这个时代，我们究竟应该怎么教《操作系统》（以及任何课程）？**

过去我每年花大量精力为学生构造各种精巧的演示工具，如今这或许不再是教学的重心了。真正重要的是把**知识网络、核心案例、设计动机和解决问题的思路**呈现给大家。比如在链接这件事上，你至少要知道有 `readelf -a` 和 `objdump` 这样的工具，能看到目标文件 `a.o` 中的重定位表和指令里预留的零字节空位（例如在 ARM 64 指令中 `bl` 留出的 26 位立即数空位）：

![使用 readelf -a 与 objdump 查看目标文件的重定位信息](images/shot_00_24_35.avif)

前两天，发明“Vibe Coding”一词的 Andrej Karpathy 又提出了 **LLM Wiki** 的概念：用一段不算长的 Prompt 指导模型维护一个不断积累、消化事实（facts）的知识库。仔细想想，我从本科一路读完博士，很大程度上就是在“人肉”建立这些知识之间的关联；而现在，AI 已经可以承担大量这样的整理工作。

对同学们而言，关键能力变成了：**提出正确的问题、把握解决问题的方向，以及具备 Critical Thinking（批判性思维）去质疑并确认结论**。理论上的推演可能会出错，但**程序的运行结果不会骗你**——当你生成了一段调用系统调用打印 `Hello` 的指令序列，真正通过自己或 AI 实现的链接器和加载器跑出 `Hello` 时，你就确凿地验证了自己的理解。

讲到这里，我有时甚至戏称自己是“人奸”，因为我想到了一个有些令人毛骨悚然的模型。假设我们拿出一本英文字典（大家现在考四六级大概不怎么捧着词典背 `a, aa, abandon...` 了）：

```python
D = {"a", "aa", "abandon", ...}
for k in [1, 2, ..., MAX_K]:
    for sentence in D**k:
        do_research(sentence)
```

就像今天我随口说出的那句话：“我们总可以在等价的描述形式之间转换。能不能用 Markdown / SVG / Emoji 来写一种可执行文件格式？”这句话也许有那么一点创意，但接下来去验证它、写代码、跑通测试、总结规律的 `do_research` 过程，已经完全可以交给拥有手脚（工具调用能力）的 AI Agent 去完成。如果把所有长度不超过上限的句子枚举一遍并交给 Agent 研究，岂不是几乎能穷尽人类所有的知识？大学未来究竟还要教什么、学什么，我也还在思考，但可以确定的是，教法与学法很快就会发生根本性的巨变。

![“我是人奸”：字典枚举与 Agent 自动化研究的思考](images/shot_00_27_45.avif)

### 1.6 Aside: Linux 内核里的加载器

*(参考时间: 00:28:58)*

回到正题：进程启动时，`execve(path, argv, envp)` 究竟在操作系统内部做了什么？**加载器其实是操作系统内核实现的一部分。**

在 Linux 内核源码中（整个代码库多达 9 万个文件），ELF 加载器的核心代码就在 `fs/binfmt_elf.c` 中。过去如果让你直接去读一个 2185 行、嵌套在 9 万个文件里的内核源文件，点开一秒钟就会被劝退；但今天，我们可以直接让 Coding Agent 打开 Linux 内核仓库去分析它。

![Coding Agent 在 Linux 内核源码中分析 fs/binfmt_elf.c](images/shot_00_31_00.avif)

看着 Agent 每次分段读取 400 行代码，消耗了约 63K 上下文，它很快就把 `binfmt_elf.c` 的关键流程梳理得清清楚楚：
1. 校验 ELF 头与数据结构的合法性；
2. 读取 Program Headers，并把所有 `PT_LOAD` 段映射进进程地址空间；
3. 调用 `create_elf_tables` 在栈上布置好我们在 System V ABI 里见过的 Initial Process Stack：`argc`、`argv`、`envp` 以及 **Auxiliary Vector（辅助向量，`auxv`）**。

其中，`auxv` 对很多同学来说一直非常神秘。还记得之前调试 **vDSO**（不进入内核即可完成的快速系统调用，由内核直接映射一段只读可执行代码到进程地址空间）时吗？程序怎么知道 vDSO 在内存的哪个地址？答案就写在 `auxv` 里的 `AT_SYSINFO_EHDR` 项中。当我们追问 Agent 这个宏是在哪里填入的，它甚至能直接跨文件在 9 万个内核文件中搜出 `ARCH_DLINFO` 宏以及 x86 架构下将 `current->mm->context.vdso` 写入 `auxv` 的具体代码行！

顺便一提，只要有代码的地方就会有 Bug——即便是内核加载器也不例外（例如讲义中提到的内核漏洞 CVE-2024-46826）。而 Coding Agent 之所以在 Linux 内核这样庞大而复杂的项目上表现得又快又好，甚至比我当年从 Linux 2.6.30 开始人肉啃源码时知道得更细、解释得更清楚，很大程度上是因为人类工程师长期严格维护了代码库的一致性（consistency），使 AI 能够高效地进行 In-Context Learning（上下文学习）。

#### Shebang (`#!`) 运行程序

*(参考时间: 00:35:20)*

Linux 内核加载器里还有一个非常有趣的特性（也可以说是 UNIX 对注释符号的巧妙“滥用”）：**Shebang（`#!`）**。

平时大家写一个 Bash 或 Python 脚本（例如 `a.sh`），在第一行写上 `#!/bin/bash`，再执行 `chmod +x a.sh`，之后就能直接 `./a.sh` 运行。但 `a.sh` 明明是一个纯文本文件，为什么它能像二进制程序一样被直接执行？如果把文件名改成 `a.txt`（同样带有 `+x` 权限和 `#!` 头），它照样能执行；而用 `strace ./a.sh` 追踪，你会发现 Shell 确实直接对 `./a.sh` 发起了 `execve` 系统调用，没有任何魔法！换言之，你在自己的 C 程序里直接 `execve("./a.sh", ...)` 或 `execve("./a.py", ...)` 也是完全合法的。

这个机制 100% 硬编码在内核加载器 **`fs/binfmt_script.c`** 里。内核在尝试执行一个文件时，会先读入文件头部的若干字节来判断魔数：如果不是 `\x7fELF`，而是 `#!`（`bprm->buf[0] == '#' && bprm->buf[1] == '!'`），内核就会把它当作脚本交给解释器处理：

```c
/* Not ours to exec if we don't start with "#!". */
if ((bprm->buf[0] != '#') || (bprm->buf[1] != '!'))
    return -ENOEXEC;
...
file = open_exec(i_name);
```

![Linux 内核 fs/binfmt_script.c 中的 #! 魔数检查](images/shot_00_38_10.avif)

它具体是如何传递参数的呢？我们来做一个小实验：先写一个 C 程序 `a.c`，编译成打印所有 `argv` 参数的可执行文件 `A`（回顾一下：`argv[0]` 通常是命令行上调用的程序路径名，用引号括起来的串会作为一个整体参数，否则按空格拆分成多个参数）。接着创建一个脚本文件 `S`（赋予可执行权限），第一行写上：

```text
#!./A B C
```

此时执行 `./S 123`，观察输出会发现一个精妙的参数重组规则：

- `Path("S").read_text() == "#!A B C"`
- 执行 `./S x y` $\longrightarrow$ 在 Linux 上等价于内核发起 `execve("./A", ["./A", "B C", "./S", "x", "y"], envp)`

![Shebang 脚本参数传递实验](images/shot_00_40_25.avif)

也就是说，内核把第一行 `#!` 后面的解释器路径作为新程序执行，把解释器后面的**所有剩余文本**原封不动地当作 `argv[1]`，再把**脚本文件自身的路径（如 `./S`）**放在后面，最后接上用户原本传入的命令行参数 `x`、`y`，这样 `bash` 或 `python` 才能知道自己要读哪个脚本文件。

这里还有一个 UNIX 历史留下的小彩蛋：POSIX 标准漏掉了对 `#!` 行内多个参数如何拆分的规定。因此 **Linux 会把 `"B C"` 合并成一个参数**传给解释器；但如果你在 **macOS (BSD)** 上运行完全相同的实验，`argv[1]` 会是 `"B"`、`argv[2]` 会是 `"C"`，被拆成了两个参数。此外，如果 `#!` 后面写的是一个目录（如 `#!..`）或者一个不存在的路径（如 `#!nonexist`），内核加载器依然会老老实实地把它们当成路径去尝试 `open_exec`，并最终返回错误（如指出解释器是一个目录或找不到可执行文件）。

```mermaid
graph TD
    A["用户态调用 execve(path, argv, envp)"] --> B["内核读取文件头部缓冲 bprm->buf"]
    B --> C{"检查文件魔数"}
    C -- "0x7f E L F" --> D["binfmt_elf.c: 解析 Program Headers"]
    D --> E["映射 PT_LOAD 段到内存并构建初始栈 (argc/argv/envp/auxv)"]
    C -- "#! (Shebang)" --> F["binfmt_script.c: 解析第一行解释器路径 A 与参数选项"]
    F --> G["重组参数为 [A, opts, path, argv[1..]] 并递归 open_exec(A)"]
    C -- "其他无效格式" --> H["返回 -ENOEXEC 错误"]
```

---

## 2. 动态链接和加载

*(参考时间: 00:43:42)*

讲完了静态链接与内核加载，接下来思考一个现实问题。在早期的 `a.out` 时代，所有程序都是静态链接的——这意味着每个可执行文件都要把 `libc` 等库函数的代码完整复制一份塞进自己的文件里。当 `libc` 只有几 KB 时这还能接受；但如今的 `libc` 动辄几 MB，我的系统里仅仅 `/usr/bin` 目录下就有 2100 多个可执行文件，`/usr/lib` 下更是存放着海量如 `libdbus`、`libXrender`、`libmenu` 等公共库。如果每个程序都静态塞一份副本，会立刻带来几个严重问题：

### 2.1 为什么需要动态链接？

1. **磁盘与内存空间的巨大浪费**：上万个程序如果各带一份 `libc`，磁盘空间被大量重复占用。如果把应用程序“拆解”成程序自身的代码和独立的共享库（Shared Object，如 `libc.so`、`libm.so`），整个系统只需保留一份副本。
2. **独立升级与安全补丁**：假设今天 `libc` 被发现了一个高危安全漏洞，明天官方发布了补丁。如果系统里有一万个静态链接的程序，你得把一万个程序全部重新编译分发一遍；而使用动态链接，只要接口保持兼容（遵循语义化版本控制 Semantic Versioning，当然这也可能引发“Dependency Hell 依赖地狱”），只需独立升级系统里那一份 `libc.so` 即可。
3. **大型项目的模块化分解**：像 Java 虚拟机 `libjvm.so`、Android 运行时 `libart.so` 都是通过动态库拆分的典型例子。包括大家在实验课上做的处理器模拟器 **NEMU**，我们一直建议把 NEMU 编译成 `libnemu.so`——就像把一块 CPU 芯片插上主板一样，将你的 CPU 模拟逻辑动态加载进外设框架中运行，还能随时把你的 CPU 和参考实现一起加载对比，实现 **Differential Testing（差分测试）**。

如果用 `pmap` 查看当前终端 Shell（如 `fish`）的地址空间，可以清晰地看到它的内存里确实映射了 `libc.so`、`libm.so`、`libgcc_s.so`、`libpcre2` 等一系列共享库的代码段（`r-x`）和数据段（`rw-`）。

![使用 pmap 查看进程地址空间中的动态链接库映射](images/shot_00_47_48.avif)

### 2.2 探索动态链接的行为：`libbloat.so` 共享实验

*(参考时间: 00:48:22)*

依靠虚拟内存和 `mmap` 机制，动态链接还带来一个惊人的好处：**不仅磁盘上只有一份副本，在物理内存中，无论多少个进程同时加载它，那些只读的代码与数据段也同样只有一份物理内存副本！**

光听老师讲可能不够直观，我们可以用程序亲自验证这一点。课堂上我用 Vibe Coding 准备了一个名为 `bloat` 的实验：

1. 编译一个动态库 `libbloat.so`，里面包含一个由内联汇编生成的巨大函数 `bloat()`——整整 10M 条 `nop` 指令。在 ARM64 架构下每条 `nop` 占 4 字节（x86 上 `0x90` 占 1 字节），因此这个共享库的代码体积高达 **40 MB**。
2. 编写测试程序 `sample.c`，通过 `dlopen` 动态加载 `libbloat.so`，调用 `bloat()` 并用 `%p` 打印出该函数在进程地址空间中的虚拟地址。

多次在后台运行 `sample`，你会发现每次打印出的 `bloat()` 地址都在不断变化（虽然都在 `0xffff...` 高位区间附近）。这是 **ASLR（Address Space Layout Randomization，地址空间布局随机化）** 的作用：`mmap` 在未指定固定映射地址时，会随机挑选虚拟地址位置。这也同时证明了动态链接库必须是**位置无关代码（Position Independent Code, PIC）**——无论它被映射到进程虚拟地址空间的哪个随机地址，都能正确运行。

接下来是见证奇迹的时刻：我让 AI Agent 直接帮我在后台启动 **1,000 个** `sample` 进程。如果每个进程都在物理内存中独占一份 40 MB 的 `libbloat.so`，那么 1,000 个进程总共需要消耗 **40 GB** 内存——而我这台演示机器总共只有 **8 GB** 内存，系统早该彻底卡死甚至崩溃了。但运行 `free` 命令查看内存状态，系统依然只用了 4.7 GB（其中还包含开着 VS Code、Claude Code 以及 Buffer/Page Cache），丝毫没有卡顿！

![后台运行 1000 个 sample 进程后使用 free 查看内存占用](images/shot_00_52_20.avif)

紧接着我们还可以用之前在管道可视化实验中用过多次的 `/proc/[pid]/fd` 和 `/proc/[pid]/maps` 来进一步探究：随机挑选一个 `sample` 进程查看它的 `maps`，确实映射了 `libbloat.so`。那么，有没有工具能直接查出全系统到底有多少个进程引用了 `libbloat.so`？问一下 AI，它会告诉你 **`lsof`（List Open Files）**。执行 `lsof libbloat.so`，屏幕上立刻列出了 1,001 个引用（1,000 个 `sample` 进程，外加正在执行查询的 `lsof` 进程自身）。

![使用 lsof 查看系统中所有引用 libbloat.so 的进程](images/shot_00_54_45.avif)

再追问一步：`lsof` 又是怎么实现找到这些引用的？用 `strace -e openat lsof libbloat.so`（过滤 `open` 相关系统调用）就能立刻看穿它的本质——和大家之前写的 `pstree` 实验完全一样，**`lsof` 也是通过遍历整个 `/proc` 文件系统（procfs），扫描所有进程的描述符和 `maps` 文件来实现的**。当你把实验课上投入心血做过的知识点与课堂上这些神奇工具联系在一起时，整个操作系统的图景就彻底贯通了。

### 2.3 动态链接程序的加载：先有鸡还是先有蛋？

*(参考时间: 00:57:20)*

接下来我们要探讨一个“细思恐极”的问题：**先有鸡还是先有蛋？**

回顾之前调试 `musl-gcc -static` 编译出的静态链接程序时，我们知道入口符号 `_start` 位于 `crt1.o` 中，它会调用 `__libc_start_main`，最终再跳转到用户的 `main()`。现在考虑一个**动态链接**的 `a.out`：
- `_start` 所在的 `crt1.o` 依然静态链接在 `a.out` 自身里；
- 但 `__libc_start_main` 属于 `libc` 库函数，为了节省空间，它应当放在动态库 `libc.so` 里！

那么问题来了：**当内核执行 `execve` 把动态链接的 `a.out` 映射进内存后，`libc.so` 还没有被加载，究竟是谁负责把 `libc.so`（以及 `__libc_start_main`）加载进内存的？**

计算机世界里没有魔法。如果在期末考试里问：“动态链接的 `a.out` 启动后执行的第一条指令在哪里？”我敢说至少一半同学会答错成 `_start`。让我们分别用 `musl-gcc` 和 `gcc` 编译同一个程序，再用 `file` 和 `readelf -a` 查看它们的 ELF 头和 Program Header，真相就在其中：**动态链接的 ELF 文件里多了一个名为 `INTERP`（或 `PT_INTERP`）的段，写明了一个“程序解释器（Program Interpreter）”的路径**：

- 用 `musl-gcc` 编译时，它的 interpreter 是 `/lib/ld-musl-aarch64.so.1`（符号链接直接指向 `musl` 的 `libc.so`）；
- 用 `gcc` 编译时，它的 interpreter 是 GNU glibc 的 `/lib/ld-linux-aarch64.so.1`（x86-64 上则是 `/lib64/ld-linux-x86-64.so.2`）。

这个 `ld.so` / `ld-linux.so`，就是所有动态链接程序的统一加载器入口！

为了亲眼验证，我们在 GDB 中用 `starti` 启动动态链接程序，并执行 `info proc mappings`：

![GDB starti 调试动态链接程序，停在动态加载器入口](images/shot_01_02_10.avif)

可以看到，**在进程执行第一条指令的那一刻**：
1. 进程地址空间里只有 `a.out` 自身、内核映射的 `vDSO`，以及内核根据 `PT_INTERP` 字段顺手加载进来的解释器 `ld-linux.so`（或 `ld-musl`）——**此时 GNU `libc.so` 根本还没有被加载进来！**
2. CPU 的初始 `PC` 指针并不指向 `a.out` 的 `_start`，而是指向解释器 `ld.so` 内部的入口（例如 `musl` 中的 `_dlstart` 跳板汇编与 `_dlstart_c` 函数）。此时栈指针 `SP` 依然指向内核准备好的 Initial Process Stack（`argc`、`argv`、`envp`、`auxv`）。
3. 随后，用户态的动态加载器 `ld.so` 开始运行，通过 `mmap` 系统调用把 `libc.so` 等程序依赖的所有动态链接库逐一加载到内存并完成符号重定位。
4. 只有当全部动态库都就绪后，控制权才会跳转回 `a.out` 自身的 `_start`（即 `crt1.o`），此时在 `_start` 处打断点并查看 `info proc mappings`，就能看到 `libc.so` 已经稳稳地出现在地址空间中了。

![对比 starti 与停在 _start 时的进程地址空间映射](images/shot_01_06_45.avif)

甚至，这个“解释器”真的没有任何神秘之处——它就是 `a.out` 文件里的一段普通字符串。课堂上我直接用编辑器打开编译好的二进制文件，强行把路径字符串里的 `64` 改成了 `65`（变成 `ld-musl-aarch65.so.1`）。再运行 `./a.out` 时，内核按图索骥找不到这个文件，直接报错拒绝加载；而只要我创建一个指向原文件的符号链接补上这个名字，`a.out` 就立刻又能正常运行了！这意味着，你完全可以自己 Vibe Coding 写出一个自定义的动态加载器，把任何 ELF 的 `INTERP` 改成你的加载器路径，它就真的能接管整个程序的启动。

```mermaid
sequenceDiagram
participant Kernel as "Linux 内核 (execve)"
participant LD as "动态加载器 (ld-linux.so)"
participant App as "应用程序 (a.out: _start)"
participant Libc as "共享库 (libc.so)"

Kernel->>Kernel: 读取 a.out 的 PT_LOAD 与 PT_INTERP
Kernel->>LD: 将 ld-linux.so 映射至内存，准备初始栈 (argv/envp/auxv)
Note over Kernel,LD: 进程第一条指令 PC 指向 ld-linux.so 入口 (_dlstart)
LD->>LD: 解析环境变量 (LD_LIBRARY_PATH / LD_PRELOAD 等)
LD->>Libc: 通过 mmap 系统调用加载 libc.so 及其他依赖库
LD->>LD: 完成符号解析与重定位 (GOT/PLT)
LD->>App: 跳转到 a.out 的 _start (crt1.o)
App->>Libc: 调用 __libc_start_main()
Libc->>App: 调用用户编写的 main()
```

### 2.4 Aside: 阅读 `ld.so` 手册

*(参考时间: 01:09:44)*

其实关于动态链接器和加载器的海量底层细节，课堂上不可能事无巨细地全部讲完（甚至我自己平时也记不全，都是需要时查手册）。但今天我必须给大家指明一座“打开系统世界大门的金矿”——**`man 8 ld.so`**。

哪怕今天这节课你只记住执行一句 `man -P cat ld.so | claude "Summarize"`，就已经值回票价了。这份手册记录了 GNU glibc 动态加载器几乎所有强大而有趣的行为，包括环境变量控制和相关工具（以及手册末尾往往藏着宝藏的 `SEE ALSO` 小节）：

- **`LD_LIBRARY_PATH`**：类似 `PATH`，告诉解释器去哪些目录寻找 `.so` 动态库。当年在《计算机系统基础》里自己编译动态库默认加载不到，就是因为没设置这个变量——现在你知道了，并没有什么魔法，纯粹是 `ld-linux.so` 在启动时会读取这个环境变量。
- **`LD_DEBUG=libs ls`** 与 **`ldd`**：`LD_DEBUG=libs` 可以实时打印加载器在启动时搜索和加载了哪些共享库（试着用它启动一下 VS Code，你会看到一长串令人震撼的依赖加载日志）。而 `ldd`（例如 `ldd /bin/ls` 或 `ldd $(which gcc)`）则相当于“假装启动加载器”，递归解析出可执行文件依赖的所有共享库路径。
- **`LD_BIND_NOW=1`**：关闭延迟绑定（Lazy Binding），要求加载器在程序启动时就一次性解析完所有符号，非常适合用于调试或覆盖边缘测试分支。
- **`LD_SHOW_AUXV=1 ls`**：让动态加载器直接打印出内核通过初始栈传递给运行时的全部辅助向量（`auxv`）。多次运行 `LD_SHOW_AUXV=1 ls`，你会亲眼看到 `AT_SYSINFO_EHDR`（即 vDSO 入口地址）和 `AT_RANDOM`（栈上随机数地址，用于 ASLR 和栈保护 Canary）每次都在发生变化。拿不准某个字段含义时，直接把输出管道给 AI Agent，它立刻就能给你逐条解释清楚（如硬件平台 `aarch64`、CPU 能力位、`vDSO` 地址等）。

![LD_SHOW_AUXV=1 打印内核传递给运行时的辅助向量](images/shot_01_14_35.avif)

#### `LD_PRELOAD` 与“变速齿轮”

*(参考时间: 01:16:04)*

`ld.so` 手册里还藏着一个极其好玩的大彩蛋：**`LD_PRELOAD`**。

动态链接器在解析符号时，默认遵循一种**“先到先得（占坑）”**的机制：谁先被加载并首次满足了某个未定义符号（例如 `printf` 或 `malloc`），后续所有调用就全部绑定到它身上。因此，只要我们通过 `LD_PRELOAD` 环境变量在任何系统库加载**之前**强行预加载一个自定义的 `.so`，就可以把程序原本要调用的任意动态库函数“Hook（勾住）”并覆盖掉——既可以完全替换它的行为，也可以在调用原函数前后插入自己的逻辑（比如非侵入式地记录每一次 `malloc`/`free` 日志，用来排查 Use-After-Free 等内存错误）。

于是，我只对 AI 说了一句话：“帮我通过 `LD_PRELOAD` 覆盖所有和时间相关的函数（time-related functions），实现一个**变速齿轮**。”AI 很快就交出了 `libwheel.so`：它 Hook 了 `gettimeofday`、`clock_gettime`、`usleep`、`alarm`，甚至还贴心地考虑到了图形界面和终端程序常用的 `select` / `poll` 超时等待参数，在程序启动时记录基准时间并按 10 倍速率维护虚拟时间流逝。

课堂上，我们用正常速度和 `LD_PRELOAD=./libwheel.so` 分别运行了终端贪吃蛇游戏 `nsnake`、《黑客帝国》字符雨 `cmatrix` 以及普通的 `sleep 1` 命令：原本慢悠悠的贪吃蛇和字符雨瞬间开启了 10 倍狂飙模式（快到把终端模拟器都刷卡了），而 `sleep 1` 也仅用 0.1 秒就干脆利落地返回了！

![使用 LD_PRELOAD=./libwheel.so 开启 10 倍“变速齿轮”](images/shot_01_19_50.avif)

顺着这个思路，AI 还知道许多 `LD_PRELOAD` 可以玩的“花活”：
- 覆盖图形库接口 `glXSwapBuffers`（如修改深度测试或线框渲染状态），实现游戏“透视外挂”；
- 劫持 `rand()` 和随机数种子函数——这也提醒我们，在迎新晚会抽奖程序里，即便代码开源，只要运行环境存在劫持，随机结果也是不可信的；
- 像 `strace` 那样实现非侵入式的 `malloc`/`free` 内存分配追踪日志。

### 2.5 Aside: 实现动态链接（PLT 与 GOT）

*(参考时间: 01:22:17)*

最后，用一点时间快速窥探一下**动态链接在机器指令层面是如何实现的**（这部分细节不要求大家死记硬背，建立直觉即可）。

以大家更熟悉的 x86-64 为例，假设 `main()` 里同时调用了两个函数：一个是同在 `a.out` 内部（位于 `foo.c`）的 `foo()`，另一个是动态库里的 `printf()`。编译器在单独编译 `main.c` 时其实一视同仁——它并不知道两者究竟在哪里，于是统一生成一条留空 4 字节偏移的 `call 0x00000000` 指令，并附带一条 `PC-relative 32` 重定位信息。

等到静态链接生成 `a.out` 时：
- 对于 `foo()`，它和 `main()` 都在同一个可执行文件内，相对偏移量已经确定且通常就在附近，链接器直接把偏移算出来填进那 4 个字节即可；
- 但对于 `printf()`，它在 **64 位地址空间**（目前通常有效位数为 48 位）的任意随机位置，甚至在链接 `a.out` 时根本不知道它将来会被 `ld.so` 映射到哪里！而且无论在 ARM64 还是 x86-64 上，直接跳转指令的立即数范围都非常有限（**aarch64 `bl` 指令只有 26 位立即数，寻址范围 $\pm 128\text{ MB}$；x86-64 `call` 指令只有 32 位立即数，寻址范围 $\pm 2\text{ GB}$**），根本不可能一条相对跳转指令就跨过整个 64 位地址空间跳到 `printf`！

怎么破局？计算机科学大师 Butler Lampson 有一句名言：

> **All problems in computer science can be solved by another level of indirection.**
> （计算机科学中的所有问题，都可以通过增加一层间接层来解决。）

于是编译器和链接器使出了一个非常聪明的技巧：如果函数在同一个二进制文件内（`same_binary()`），就直接相对跳转；如果不在，就跳转到 `a.out` 自己内部预先生成的一小段跳板代码（Trampoline Code）——**`printf@PLT`（Procedure Linkage Table，过程链接表）**。这段 PLT 离 `main` 很近，一条相对 `call` 指令稳稳跳得过去；而在 PLT 内部，只需要再去查一张由动态加载器 `ld.so` 在启动时填好真实 64 位地址的表格——**GOT（Global Offset Table，全局偏移表）**，执行一条 `call *GOT[printf]` 的间接跳转，就准确到达 `libc.so` 里的 `printf` 了！

![动态链接中的 PLT 与 GOT 两级跳转示意](images/shot_01_26_05.avif)

```mermaid
graph LR
    Main["main() 调用指令: call printf@PLT (相对偏移)"] --> PLT["PLT 跳板区 (.plt): printf@PLT"]
    PLT -->|"间接查表 jmp *GOT[printf]"| GOT["GOT 表 (.got.plt): 存放 ld.so 填充的 64 位真实地址"]
    GOT -->|"跳转至随机化的高地址空间"| Libc["libc.so 中的真实 printf() 实现"]
```

#### PLT 没能解决数据的问题

*(参考时间: 01:27:25)*

然而，PLT 这套两级跳转只能解决**代码调用**的间接层问题，**它没能解决外部全局数据的访问问题**：

```c
extern int x;
x = 1;
```

当你写下 `x = 1;` 时，编译单元同样不知道 `x` 究竟在当前这个 `.so`/可执行文件里，还是在另一个动态链接库里！

- 如果编译时指定 `-fno-PIC`（非位置无关代码，编译器假设变量就在本地），编译出的就是一条极其高效、直接按 RIP 相对寻址存储的指令（例如 `movl $1, x(%rip)`）；
- 但如果要编译动态库或位置无关代码（使用 **`-fPIC`**），编译器就不得不做最坏的打算：对所有 `extern` 全局数据默认增加一层通过 GOT 的间接访存（先从 `GOT[x]` 取出 64 位地址放到寄存器，再向该地址写入 `1`，例如 `mov GOT[x], %rdi; mov $1, (%rdi)`）。

![对比 -fno-PIC 与 -fPIC 编译 extern 数据访问的指令差异](images/shot_01_28_40.avif)

这也解释了一个令人颇感无奈的性能差异：主程序 `main` 访问全局流 `stdout` 时可以很高效，但动态库（如 `libwheel.so`）访问 `stdout` 就必须多走一次 GOT 查表，相对低效。为了消除不必要的开销，工程上往往需要用一些“hack”去手动提示编译器——比如在确认符号仅限本动态库内部使用时，为其加上 **`__attribute__((visibility("hidden")))`**，告诉编译器不必为它走这层多余的间接访问。

---

## 核心要点总结

可执行文件本质上是“进程初始状态的描述”。ELF 格式虽然强大且紧凑，但对人类极不友好；一旦抓住链接（符号解析与重定位）和加载（内存映射与初始栈构造）的核心概念，我们不仅能借助 AI 理解内核加载器（`binfmt_elf.c`、`binfmt_script.c`）乃至设计更可读的格式（如 FLE），还能用好动态链接通过 PLT/GOT 带来的内存共享、热更新与 `LD_PRELOAD` 等现代操作系统核心机制。

---

## 附：官方参考与延伸阅读

1. **课程资料与讲义**
   - 课程主页：[南京大学《操作系统原理》2026 春季学期](https://jyywiki.cn/OS/2026/)
   - 本讲官方讲义：[lect11.md](https://jyywiki.cn/OS/2026/lect11.md)
2. **标准规范与手册（第 1 节：静态链接和加载）**
   - UNIX `a.out(5)` 格式手册：[FreeBSD Manual: a.out(5)](https://man.freebsd.org/cgi/man.cgi?a.out(5))
   - System V ABI 规范（Section 3.4 *Process Initialization*，Section 4 *Object Files*）：[sysv-abi.pdf](https://jyywiki.cn/OS/manuals/sysv-abi.pdf)
3. **教学思想与实验演示（第 1.4 – 1.6 节）**
   - Funny Little Executable (FLE) 演示项目：[jyywiki.cn/OS/demos/virtualization/fle](https://jyywiki.cn/OS/demos/virtualization/fle)
   - Andrej Karpathy 的知识库方法论：[Andrej Karpathy’s LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
   - Linux 内核 ELF 加载器源码：[fs/binfmt_elf.c](https://elixir.bootlin.com/linux/latest/source/fs/binfmt_elf.c)
   - Linux 内核加载器漏洞示例：[CVE-2024-46826](https://cvefeed.io/vuln/detail/CVE-2024-46826)
   - Linux 内核 Shebang 脚本加载器源码：[fs/binfmt_script.c](https://elixir.bootlin.com/linux/latest/source/fs/binfmt_script.c)
   - Shebang 参数传递演示项目：[jyywiki.cn/OS/demos/virtualization/shebang](https://jyywiki.cn/OS/demos/virtualization/shebang)
4. **动态链接实验与标准（第 2 节：动态链接和加载）**
   - 语义化版本控制（独立升级参考）：[semver.org](https://semver.org)
   - 动态链接库内存共享实验（`libbloat.so`）：[jyywiki.cn/OS/demos/virtualization/bloat](https://jyywiki.cn/OS/demos/virtualization/bloat)
   - `LD_PRELOAD` 变速齿轮实验（`libwheel.so`）：[jyywiki.cn/OS/demos/virtualization/wheel](https://jyywiki.cn/OS/demos/virtualization/wheel)
5. **推荐教材阅读（*Operating Systems: Three Easy Pieces*）**
   - 第 17 章 - *Free Space Management*
   - 以下为选读（考试不涉及）：第 18 章 - *Introduction to Paging*、第 19 章 - *Translation Lookaside Buffers*、第 20 章 - *Advanced Page Tables*、第 21 章 - *Swapping: Mechanisms*、第 22 章 - *Swapping: Policies*、第 23 章 - *Complete VM Systems*

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
