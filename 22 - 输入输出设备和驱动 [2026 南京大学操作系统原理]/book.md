# 第 22 讲：输入输出设备和驱动

- **课程**：南京大学《操作系统原理》2026 春季学期
- **讲师**：蒋炎岩 (jyy)
- **课程主页**：https://jyywiki.cn/OS/2026/
- **官方讲义**：https://jyywiki.cn/OS/2026/lect22.md
- **原视频**：https://www.bilibili.com/video/BV1dYLq6gE8W/
- **版权声明**：CC BY-NC 4.0（署名归南京大学蒋炎岩）

## 目录

1. [回顾与引子：打开操作系统对象的黑盒](#1)
2. [I/O 设备的本质：计算与物理世界之间的桥梁](#2-io)
3. [从一根线到磁盘：简单 I/O 设备剖析](#3-io)
4. [更有趣的设备：当设备本身成为一台“小计算机”](#4)
5. [打破边界：协处理器、异构加速器与总线](#5)
6. [程序视角的 I/O 设备与设备驱动程序](#6-io)
7. [`ioctl` 与真实设备的复杂性](#7-ioctl)
8. [附：官方参考与延伸阅读](#_2)

## 1. 回顾与引子：打开操作系统对象的黑盒

*(参考时间: 00:00:00)*

在前面的课程中，我们已经完成了操作系统三大核心主题中的两个部分：**虚拟化（Virtualization）**与**并发（Concurrency）**。

在虚拟化部分，我们构建了一个经典的 UNIX 进程与系统调用世界：从最底层的 `syscall` 出发，一层一层向上搭建出 `libc`，进而在其上构筑起整个 Linux 应用生态。讲完这个经典的单线程 UNIX 世界之后，我们引入了多线程 API `spawn(T_worker)` 和 `join`——结果一不小心打开了“魔鬼的盒子”，带大家在并发编程中经历了一番“从入门到放弃”。虽然理论上所有并发场景都可以用 `spawn` 来理解，但为了追求加速比、迎合程序员习惯或匹配硬件的高效实现，并行计算、JavaScript 异步编程乃至 GPU 异构计算各自演化出了截然不同的编程模型。

随着这两部分的收尾，我们终于可以补上操作系统课程的最后一块拼图——**持久性（Persistence）**与**操作系统中的对象**。在早先讨论系统调用时，我们反复提到：可以用 `open` 打开操作系统对象，获得一个极其重要的概念——**文件描述符（File Descriptor）**，也就是指向操作系统对象的“把柄（Handle）”。在 UNIX 和 Linux“**Everything is a file（一切皆文件）**”的设计哲学下，通过同一套文件系统 API 就能访问系统中的万事万物：

- 想查看进程树长什么样，可以去遍历 `procfs`（`/proc`）目录；
- 想查看某个进程的地址空间映射，只需读取 `/proc/<pid>/maps`；
- 终端（`tty`）、磁盘（`disk`）等形形色色的设备，在应用程序眼里也都表现为文件对象。

此前我们只是把 `tty`、`disk` 当作现成的黑盒来直接调用。从今天这节课开始，我们要正式打开这个黑盒。虽然今天作为 Persistence 板块的第一课，还不会直接深入持久数据的存储结构，但它是一切存储与交互的物理基石：**输入/输出（I/O）设备究竟是如何工作的？操作系统又如何将其抽象为文件与驱动程序？**

## 2. I/O 设备的本质：计算与物理世界之间的桥梁

*(参考时间: 00:02:18)*

### 2.1 这是你实际上“看到”的计算机

回想一下，大家第一次接触电脑——可能是在小学的微机课上，或者家里买回第一台台式机时——你看到显示器、键盘、鼠标和主机箱，会不由自主地认为“这些加起来就是电脑”。

但进入计算机科学专业后，我们在数字逻辑电路课上花了大量时间讲逻辑门，在计算机系统基础课上花大量时间讲 CPU 和内存——然而你日常使用电脑时，**这些东西全都是看不见的**。你真正每天看得到、摸得着、直接与之交互的键盘、屏幕、鼠标、摄像头、打印机，全都是 **I/O 设备**。

![桌面外设与计算机 I/O 设备全景](images/shot_00_03_20.avif)

为什么它们要叫做输入/输出设备（Input / Output Devices）？注意这里的方向是以 **CPU 为中心**来定义的：

- **输入（Input）**：从机器外部获取数据送入 CPU；
- **输出（Output）**：将 CPU 计算出的结果推送到机器外部。

（站在机器外部人的视角看，输入输出刚好相反，所以必须明确这是站在 CPU 的视角。）

在《计算机系统基础》以及写 NEMU 模拟器实验时，我们知道“Everything is a state machine”：CPU 状态无非是内部寄存器和内存里的 `0` 与 `1`。这套纯计算状态本身无法干涉物理世界——就像人类的大脑被封闭在颅骨之内，若想感知外界，就必须借助眼睛和耳朵；若想改变世界，就必须靠手和脚。**I/O 设备就是计算机的眼睛、耳朵、手和脚，是“纯计算世界”与“物理世界”之间的桥梁。**

### 2.2 Canonical Device Model：简单到不能再简单的接口模型

从硬件接口来看，I/O 设备的模型简单到令人惊讶：**任何一个设备，本质上只是一个能与 CPU 交换数据的接口/控制器**。无论设备内部机械或电路有多复杂，在硬件连线上它就是几组约定好功能的“线”，表现为若干个**寄存器（Registers）**，大致分为三类：

- **Status（状态寄存器）**：供 CPU 读取设备当前是否就绪（Ready）、是否忙碌或出错；
- **Command（命令寄存器）**：供 CPU 向设备下发控制指令（例如开始打印、中止当前任务）；
- **Data（数据寄存器）**：供 CPU 与设备之间传输具体数据。

![Canonical Device Model 经典设备接口模型](images/shot_00_06_50.avif)

CPU 如何读写这几个寄存器？硬件工程师通过**地址译码器（Address Decoder / 多路选择器）**，把设备的寄存器映射到CPU 可访问的地址空间中，主要有两种方式：

1. **Port I/O（独立 I/O 端口空间）**：例如 x86 架构除了内存地址空间外，还有一套独立的 I/O 端口编号，CPU 必须使用专门的 `in` 和 `out` 指令去读写某个端口号对应的设备寄存器；
2. **MMIO（Memory-Mapped I/O，内存映射 I/O）**：例如 ARM 和 RISC-V 架构，直接给设备寄存器赋予一个物理内存地址（比如 `0x123456`）。CPU 照常执行 `load`/`store` 指令，地址译码电路判断地址落在该区间后，就会把读写请求转发给设备寄存器而非内存条。

```mermaid
graph TD
    CPU["CPU (执行指令 / 状态机)"] -->|"Port I/O (in/out) 或 MMIO (load/store)"| Decoder["Address Decoder (地址译码/多路选择器)"]
    Decoder -->|"常规内存地址"| Mem["物理内存 (RAM)"]
    Decoder -->|"设备映射地址"| Regs["设备控制器寄存器 (Status / Command / Data)"]
    Regs -->|"控制物理动作或采样"| World["物理世界 (打印机/磁盘/LED/摄像头)"]
    Regs -.->|"数据就绪或状态变化"| IRQ["中断线 (Interrupt Line)"]
    IRQ -.->|"触发跳转至中断处理程序"| CPU
```

### 2.3 中断机制与并发视角下的设备唤醒

*(参考时间: 00:07:17)*

除了被动等待 CPU 来读写寄存器，一个真正的 I/O 设备还可以连一根**中断线（Interrupt Line）**到 CPU（就像时钟中断确保操作系统处于绝对“霸权”地位、不会被用户态死循环卡死一样）。当设备的数据准备好时，它可以拉低（或拉高）中断线电平，向 CPU 发送中断信号。

如果我们用前面并发课上熟悉的信号量来理解操作系统内核是如何“消化”一次设备中断的，整个流程其实非常直观：

1. 操作系统内核中存在一个处理该设备的内核线程 `T_device`，它在没有数据到来时对某个信号量执行 `P(sem)` 阻塞等待；
2. 当外部设备数据就绪并触发中断，只要处理器未关中断，CPU 就会强制跳转到操作系统预设好的中断处理程序（Interrupt Handler）；
3. 中断处理程序读取或确认硬件状态后，对信号量执行一次 `V(sem)`，从而唤醒正在等待的 `T_device` 线程；
4. 中断返回后，调度器再次选中 `T_device` 继续执行后续的数据搬运与响应逻辑。

```mermaid
sequenceDiagram
    participant Dev as "I/O 设备"
    participant CPU as "CPU 中断处理程序"
    participant Thread as "内核设备线程 T_device"
    Note over Thread: "执行 P(sem) 等待设备数据"
    Dev->>CPU: "数据就绪，拉动中断线 (IRQ)"
    CPU->>CPU: "保存现场，强制跳转至中断处理入口"
    CPU->>Thread: "执行 V(sem) 唤醒线程"
    CPU-->>Thread: "中断返回，调度器切回 T_device"
    Thread->>Dev: "读取 Data 寄存器并处理数据"
```

当然，实际操作系统的中断上半部/下半部实现会更精细一些，但核心原理与多线程编程中的同步别无二致。**从原理上讲，I/O 设备的全部秘密到这里就已经讲完了**——接下来，我们要从最简单的设备一路看到最复杂的系统，看这层薄薄的寄存器接口是如何演化出今天丰富多彩的硬件世界的。

## 3. 从一根线到磁盘：简单 I/O 设备剖析

*(参考时间: 00:09:24)*

### 3.1 GPIO 与“核弹发射器”：只需要一根线的 I/O 设备

最极简的 I/O 设备莫过于一颗 LED 灯。在树莓派（Raspberry Pi）这类开发板上，存在大量 **GPIO（General Purpose Input/Output，通用输入输出）** 引脚：某个内存映射寄存器的某一位直接（经过限流电阻）连着一颗发光二极管。只要 CPU 往这个内存地址写入 `0` 或 `1`，对应引脚的电压就会在 `0V`（Logic 0）与 `3.3V`（Logic 1 / VCC）之间切换，灯就会随之熄灭或点亮。

在课堂现场，jyy 用一个 USB 放大显微镜对着树莓派的电源 LED 灯，演示了一段极简的 C 程序：程序通过 Linux 内核暴露的 sysfs 路径（`/sys/class/leds/.../brightness`）向内写入数值，底层的内核代码实质上就是在操作那块内存映射的寄存器。把延时参数从高频调成 `1000` 后，镜头里清晰地映出了 LED 灯变慢闪烁的画面。

![树莓派 LED 闪烁演示与 GPIO 模型](images/shot_00_11_35.avif)

不要小看这“一根线”的电平控制——**在物理原理上，能点亮一颗 LED 灯，你就能实现一台“核弹发射器”**：

- 只要你能通过程序在 GPIO 引脚上输出高低电平，就能通过放大电路驱动继电器、电磁阀或步进电机；
- 配合密码验证逻辑，验证通过则给继电器通电，就能开门、点火甚至发射导弹；
- 任何计算机上的 I/O 设备本质上都能用底层程序直接控制，只不过我们平时通常不这么裸写，而是借助操作系统提供的丰富抽象。

### 3.2 串口（UART / COM1）

*(参考时间: 00:13:17)*

有了电平控制，下一个经典的简单设备是**串口（UART，Universal Asynchronous Receiver/Transmitter）**。在早期 PC 上它叫 `COM1`（Communication 1），在 Linux 中通常映射为 `/dev/ttyS0`（在树莓派上则是绑定到 GPIO 细针脚上的 `/dev/ttyAMA10` 等节点），只要接上电传打字机或终端线，一台计算机就能真正拥有输入输出交互能力。

下面是 PC 上操作 `COM1`（基准端口 `0x3f8`）的经典 x86 代码：

```c
#define COM1 0x3f8

static int uart_init() {
  outb(COM1 + 2, 0);   // 控制器相关细节配置
  outb(COM1 + 3, 0x80);
  outb(COM1 + 0, 115200 / 9600);
  ...
}

static void uart_tx(AM_UART_TX_T *send) {
  outb(COM1, send->data); // 写数据寄存器发送字符
}

static void uart_rx(AM_UART_RX_T *recv) {
  recv->data = (inb(COM1 + 5) & 0x1) ? inb(COM1) : -1;  // 检查状态位后读数据寄存器
}
```

这段代码完美印证了 Canonical Device Model：
- 初始化时往 `COM1 + 2`、`COM1 + 3` 等控制寄存器写入波特率等配置；
- 发送字符（`uart_tx`）就是直接往 `COM1`（`0x3f8`）写入一个字节；
- 接收字符（`uart_rx`）则是先读取 `COM1 + 5` 状态寄存器的第 0 位，确认有数据到达后再从 `COM1` 读出字节，否则返回 `-1`。

![串口 UART 寄存器读写代码示例](images/shot_00_15_10.avif)

所以同学们在《数字逻辑》和《计算机系统基础》实验里写的那些简陋串口，不要觉得“太玩具”——它离真实的现代计算机硬件原理几乎只有一步之遥。

### 3.3 键盘控制器（IBM PC/AT 8042 PS/2）

*(参考时间: 00:16:39)*

如今的键盘鼠标大多是 USB 或无线蓝牙接口，但在早年的 IBM PC/AT 时代，键盘和鼠标使用的是圆口的 **PS/2 接口（8042 控制器）**。这根线内部一共只有 6 根引脚：

- `Data`（数据）、`Clock`（时钟）、`VCC`（高电平电源）、`GND`（地线），外加 2 根预留引脚。

在 x86 的 I/O 端口空间中，它被映射到 `0x60`（Data）和 `0x64`（Status / Command）。为什么当年键盘还需要“Command”寄存器？因为早期 CPU 速度极慢，许多行为直接下沉到键盘控制器硬件中执行：

- 往 `0x64` 发送命令 `0xED`：控制键盘上的 `Caps Lock`、`Num Lock` 等 LED 指示灯亮灭；
- 往 `0x64` 发送命令 `0xF3`：配置按住按键不放时的**重复延迟（Repeat Delay）和重复速率（Repeat Rate）**——当年按住 `A` 键时，是由键盘控制器每隔一小段时间自己不断往外吐出 `A` 键码，从而替 CPU 减负。

![PS/2 键盘控制器与引脚定义](images/shot_00_17_30.avif)

而现代键盘早已改变了做法：硬件只负责在按键“按下”和“松开”时各发送一次事件给软件，至于按住多久开始连发、每秒连发多少次，全部由操作系统软件层统一管理。

### 3.4 磁盘控制器（ATA / IDE）

*(参考时间: 00:19:28)*

如果自己动手装过老式台式机，一定见过那条又宽又“肥”的 40-pin IDE 排线（外加 4-pin 电源线）。它对应的 **ATA（Advanced Technology Attachment）** 磁盘控制器同样是典型的端口寄存器设备：

- Primary 通道占用端口 `0x1f0 - 0x1f7`；
- Secondary 通道占用端口 `0x170 - 0x177`。

从磁盘读取一个扇区（Sector）的经典代码 `readsect` 如下：

```c
void readsect(void *dst, int sect) {
  waitdisk();
  out_byte(0x1f2, 1);                    // sector count (1)
  out_byte(0x1f3, sect);                 // sector
  out_byte(0x1f4, sect >> 8);            // cylinder (low)
  out_byte(0x1f5, sect >> 16);           // cylinder (high)
  out_byte(0x1f6, (sect >> 24) | 0xe0);  // drive
  out_byte(0x1f7, 0x20);                 // command (read)
  waitdisk();
  for (int i = 0; i < SECTSIZE / 4; i ++)
    ((uint32_t *)dst)[i] = in_long(0x1f0); // 每次从数据端口读 4 字节
}
```

过程依然朴素得令人发指：先轮询状态端口确认磁盘就绪（`waitdisk()`），接着依次把扇区数、扇区号（LBA 地址切片）、驱动器编号写入对应寄存器，再往命令寄存器 `0x1f7` 写入 `0x20`（读命令），等磁盘准备好数据后，通过 `in_long(0x1f0)` 每次 4 字节地把整个扇区读进内存 `dst`。

![ATA 磁盘控制器接口与扇区读取流程](images/shot_00_20_00.avif)

键盘、串口、磁盘、显示器——凑齐这些寄存器接口，就已经构成了一个经典计算机世界的全部。

## 4. 更有趣的设备：当设备本身成为一台“小计算机”

*(参考时间: 00:20:25)*

### 4.1 打印机与绘图仪：穿越回 1950 年代的设计

只要任何能进行 Input/Output 的实体，都可以套用 Canonical Device Model。但你有没有想过：**一台打印机到底也是寄存器接口，CPU 往它的数据寄存器里写的究竟是什么？**

去“考古”一下半个多世纪前的老硬件手册（比如 CalComp 565 绘图仪手册，现在你甚至可以让 AI 帮你读这些老文档），会发现许多天才的设计思路。今天无论是激光打印机（热转印墨粉）还是喷墨打印机，本质都是**点阵式**地把一个个小点打到纸上；但早期机械加工做不到这么精细，最早的打印机其实是一台**拿着笔的绘图仪（Plotter）**。

![CalComp 565 绘图仪工作原理](images/shot_00_22_20.avif)

想象让你穿越回 1950 年去设计一台能画任何图形的打印机，你会怎么做？在二维平面上画画，本质上只需要三个自由度：
1. **提笔 / 落笔（Pen Up / Pen Down）**；
2. **X 轴移动**：由中间的机械臂带着笔左右移动；
3. **Y 轴移动**：由卷纸筒带动纸张前后滚动。

只要能够控制落笔与否，以及 X、Y 两个方向的移动速度和位移，任意斜率的直线、多边形乃至内置字母轮廓都能画出来！

### 4.2 PostScript、PCL 与“汇编语言解释器”

*(参考时间: 00:24:15)*

一旦绘图仪能够接受“提笔、落笔、移动”的指令序列，一件极其深刻的事情就发生了：**打印机本身变成了一台小计算机——一个程序的解释器**。

主机上的程序（如画直线 `line(x1, y1, x2, y2)` 或打印字符串 `string(x, y, ...)`）就像高级语言，经过编译器编译成由提笔、落笔、XY 位移组成的“机器代码”，通过 Data 寄存器送入打印机的内部缓存；打印机里的微控制器执行这段指令序列，就能在纸上绘出任意图形。

随着计算机算力一路狂飙，打印机内置的控制器也越来越强，人们于是设计出了更强大的**页面描述语言（PDL / DSL）**，例如惠普的 **PCL** 和 Adobe 的 **PostScript**：

```text
<ESC>*t300R           // PCL: Set resolution to 300 DPI
<ESC>*r1A             // Start raster graphics
<ESC>*b100W           // Set width of raster data (100 bytes)
<ESC>*b0M             // Set compression mode (0 = uncompressed)
<ESC>*b100V           // Send 100 bytes of raster data
<binary raster data>  // Actual image data
<ESC>*rB              // End raster graphics
```

![PCL 打印指令与页面描述语言介绍](images/shot_00_26_35.avif)

jyy 在这里顺带分享了一个关于“编程语言与生成式表达”的有趣插曲：如今的 **PostScript** 跟网页里的 **SVG** 非常相似；现在大家有了大模型（比如写论文、或者应付《形势与政策》作业时），如果觉得模型写出来的东西“AI 味”太重，其实可以让它输出一种带可嵌套多选项语法的 DSL（类似于把关键动词和名词写成 `{选项1 | 选项2}` 的结构），甚至直接让大模型生成交互式的 HTML/SVG 卡片，让你自己点选润色风格。这正是语言抽象的威力——1950 年代你只是为了驱动机械臂画一条线，一步步演化到今天，就诞生了 HTML、SVG 乃至让大模型帮你写界面。

回到 PostScript 本身：它甚至是一门**图灵完备的、基于栈（Stack-based）的编程语言**，支持循环、字体设置，核心是一个“图形状态机”——支持路径构造（不仅是直线，还有二次/三次曲线）、路径填充着色、文本渲染等。课堂上 jyy 现场演示了自己早上让 **DeepSeek** 写的一段炫酷的 `.ps` 程序，并用 `ps2pdf` 工具把它转换成 PDF 打开：里面不仅有精确排版的中文字号和字体控制（如 `setfont`、移动坐标打印标题），还有可无限放大而不失真的矢量图形。

![DeepSeek 生成的 PostScript 矢量图形渲染效果](images/shot_00_30_10.avif)

在很长一段时间里，PostScript 都是印刷与打印界的事实标准。后来出现的 **PDF** 则是 PostScript 的“安全改进版”：它保留了路径与图形描述能力，但**刻意去掉了图灵完备的编程部分**，变成了一个兼容性更好、更安全的容器格式。在今天的工作流中，我们在文本编辑器里写 LaTeX 或 Markdown，经由编译器生成 PDF，再通过 `lp` / `lpr` 命令（Line Printer Daemon）直接送进支持 PDF 的现代打印机——即便在早期没有图形界面的 UNIX 时代，开发者也是靠这套纯编程链路印出高质量的学术论文：

```mermaid
graph LR
    Src["LaTeX / Markdown 源码"] -->|"编译器"| PDL["PostScript / PDF 页面描述语言"]
    PDL -->|"lp / lpr 送入驱动"| Printer["打印机控制器 (图形状态机 / 解释器)"]
    Printer -->|"PCL / 机械控制指令"| Paper["物理纸张输出"]
```

### 4.3 摄像头（WebCam）与“免驱”奇迹 UVC

*(参考时间: 00:32:17)*

另一个非常有趣的设备是摄像头。你会发现一个神奇的现象：今天无论你在市面上买什么品牌的 USB 摄像头（包括 jyy 课堂上用来拍树莓派 LED 的那支放大镜显微镜），插到 Linux、Windows 或 macOS 上几乎全都是**“免驱”即插即用**的。

这要归功于 **UVC（USB Video Class）** 标准化协议。它严格规定了一套通信流程：

1. **枚举设备**：插上后系统识别为视频设备（Linux 下出现 `/dev/video0`、`/dev/video1`）；
2. **协商参数**：应用程序或系统与摄像头协商图像格式、分辨率、帧率及压缩方式；
   - *(课堂插曲：jyy 现场展示那支显微镜摄像头时画面色彩有点发绿异常，吐槽这多半是因为廉价山寨设备与树莓派之间某个 UVC 参数没严格按标准协商好，导致像素格式解析出了偏差。)*
3. **启动传输与逐帧读取**：正式开始后，应用以“一帧一帧”图片的形式读取未压缩数据，或 MJPEG、H.264 压缩视频流。

![UVC 免驱摄像头协议与衍生设备](images/shot_00_34_05.avif)

虽然它经过了复杂的 USB 总线协议，但底层依然没有脱离“主机与设备通过寄存器/缓冲区交换字节流”的 Canonical Device Model。正是因为 UVC 把视频流采集彻底标准化，硬件厂商才得以极其低廉的成本衍生出五花八门的产品——行车记录仪、工业显微镜、医用内窥镜、高拍仪/平板扫描仪，甚至眼球追踪鼠标，揭开外壳看，它们在操作系统眼里几乎都是同一类 UVC 设备。

## 5. 打破边界：协处理器、异构加速器与总线

*(参考时间: 00:34:41)*

### 5.1 DMA：专门执行 `memcpy` 的协处理器

前面讲的 LED、串口、键盘、磁盘、打印机、摄像头，都是“独立于计算机主机之外”的外部设备。如果我们进一步打破边界，**允许 I/O 设备直接访问计算机内部的物理内存**，会发生什么？

这就引出了**协处理器（Coprocessor）**的概念。早期如 80386 时代没有硬件浮点指令，需要外挂一块 80387 浮点协处理器，CPU 通过寄存器把浮点任务交给它算；而另一类改变计算机性能格局的协处理器，叫做 **DMA（Direct Memory Access，直接内存访问）**。

回想一下前面 ATA 读磁盘的代码：如果我要从磁盘读 `1 MB` 的数据，CPU 就必须在一个巨大的 `for` 循环里反复执行 `in_long(0x1f0)`，每次搬运 4 字节，CPU 算力被白白锁死在漫长的等待和搬运里。为了把 CPU 解放出来，硬件工程师造了一个“小号 CPU”——它没有通用指令集，被硬件写死（Hard-wired）只干一件事：**执行 `memcpy`**。

早期 IBM PC 上经典的 **Intel 8237 DMA 控制器**有 4 个通道，其硬件逻辑等价于下面这段永不停歇的死循环代码：

```c
void T_i8237() {
    while (1) {
        for (int i = 0; i < 4; i++) {  // Channel
            struct channel_t *ch = &channels[i];
            if (ch->count-- > 0) {
                if (ch->mode == READ) ch->io = ch->mem[ch->addr++];
                else ch->mem[ch->addr++] = ch->io;
                break;  // Priority
            }
        }
    }
}
```

![Intel 8237 DMA 协处理器工作模型](images/shot_00_36_30.avif)

学过多处理器编程后，这个模型就极其好理解了：DMA 就是一个与 CPU 并行运行、**共享同一块物理内存和 I/O 端口地址空间**的微型处理器。在 CPU 眼里，DMA 自己依然伪装成一组普通的寄存器——CPU 只需向 DMA 寄存器配置好源地址、目标端口/地址和传输字节数并按下“开始”，DMA 就会在后台默默完成内存与设备之间的大批量数据搬运，彻底释放主 CPU 去运行其他任务。

### 5.2 异构加速器：GPU 与 NPU

*(参考时间: 00:38:26)*

顺着“设备既能通过寄存器受控，又能访问内存”的思路继续往前走，就诞生了现代计算中最强大的设备——**GPU 和 NPU 等异构加速器**。

在上一讲讨论 SIMT 模型时，我们写过 CUDA 程序（`.cu` 文件），里面用 `<<< >>>` 启动 GPU 上运行的 `T_worker` kernel，并用 `cudaMalloc`、`cudaMemcpy` 管理数据。实际上，**GPU 本质上是一台自带内存的完整独立计算机**，只是因为它的 GDDR/HBM 显存“比金子还贵”，且主内存太慢，它通常不愿直接共享主机内存（虽然通过 `cudaMallocHost` 也可以分配主机与 GPU 共享的内存，但访问会变慢）。于是 CPU 与 GPU 的协作就变成了三者联动：

1. **控制通路**：CPU 通过写 GPU 的控制寄存器发号施令（遵循 Canonical Device Model）；
2. **数据通路**：编译好的 GPU kernel 二进制代码和输入数据原本在 CPU 主存中，由 **DMA** 协处理器高速搬运到 GPU 显存里；
3. **执行启动**：搬运完成后，CPU 写寄存器通知 GPU 从显存指定地址开始执行，成千上万个 `T_worker` 线程瞬间拉起。

```c
void T_worker(dim3 threadIdx, dim3 blockIdx, dim3 gridDim, dim3 blockDim) {
    ...
}
```

而像手机端的高通 **NPU**（例如 Qualcomm Neural Processing SDK `SNPE`）则是另一种典型形态：它没有像 NVIDIA 独立显卡那样昂贵的独立显存，而是直接与 CPU 共享主内存，开发者只需构造好输入/输出内存映射，通过接口通知它启动计算即可：

```cpp
// Qualcomm Neural Processing SDK for AI
// Input/output maps are “zdl::DlSystem::UserBufferMap&”
snpe->execute(inputMap, outputMap);
```

![GPU 与 NPU 异构加速器的控制与数据通路](images/shot_00_40_10.avif)

```mermaid
graph TD
    CPU["CPU 主机"] -->|"1. 写控制寄存器 (Canonical Model)"| GPUCtrl["GPU 控制接口"]
    CPU -->|"2. 配置传输任务"| DMA["DMA 控制器"]
    HostMem["主机内存 (代码与贴图/张量数据)"] -->|"3. DMA 高速搬运"| VRAM["GPU 独立显存"]
    GPUCtrl -->|"4. 触发执行 kernel"| SMs["GPU 流式多处理器 (运行大量 T_worker)"]
    VRAM <-->|"高带宽读写"| SMs
```

### 5.3 连接万千设备：总线（Bus）

*(参考时间: 00:40:53)*

讲到这里，一个尖锐的问题浮现了：在早期 IBM PC 时代，`0x3f8` 写死给串口，`0x60`/`0x64` 写死给键盘，`0x1f0` 写死给磁盘——但当年没人料到未来会出现成千上万种硬件。如果每次新发明一块显卡或声卡，端口地址都被写死，系统根本无法扩展。

为了解决设备无穷无尽的扩展性，计算机历史上的先驱们——那些不甘于大型机（IBM、DEC）高昂售价、在车库里造微型机的梦想家们——在主板生态中引入了开放标准**总线（Bus）**：例如 IBM PC/AT 的 **ISA（Industry Standard Architecture）** 总线和 Apple II 的 **50-pin 插槽总线**。

我们可以把**总线本身也理解为一个特殊的、拥有更多寄存器的 I/O 设备**，它充当了整个系统里 I/O 设备的**“虚拟地址空间管理器”和“注册转发中心”**：

- 硬件设备插到总线上后，寄存器地址可以由总线**动态分配**；
- CPU 只需和总线对话，就能枚举/轮询总线上挂载了哪些设备、读取设备厂商号与设备号、接收设备通过总线转发的中断，甚至直接利用总线自带的 DMA。

在课堂上，jyy 拿起一块准备好的真实显卡，对着 Intel CPU 主板上的 **PCIe 插槽**现场演示“正对卡口插到底”的物理动作——插下去的一瞬间，显卡上的金属金手指就与总线的物理引脚对齐，随后总线接管该设备并将其寄存器动态映射到内存地址空间（MMIO）中。

![CPU PCIe 插槽与显卡硬件连接演示](images/shot_00_43_25.avif)

我们在 Linux 上可以通过命令直接透视这种总线树状拓扑：
- 运行 `lspci` 可以列出挂在 PCI/PCIe 总线上的所有高速设备；
- 在 x86 系统上，USB 控制器本身也是挂在 PCI 总线上的一个设备，USB 口下又可以层层挂载 Hub 和外设；运行 `lsusb -t`，树莓派上清楚地打印出了各端口下挂的设备：其中插在最右侧接口上的正是刚刚那台 `Class=Video, Driver=uvcvideo`、传输速率 `480M` 的 UVC 摄像头。

![树莓派 lsusb -t 展示的 USB 设备拓扑与 UVC 驱动](images/shot_00_45_40.avif)

当然，总线动态发现与热插拔（Plug & Play）是一套极其复杂的工程。课程现场播放了计算机史上著名的“名场面”：**1998 年比尔·盖茨（Bill Gates）在发布会上演示 Windows 98 插入 USB 扫描仪即插即用时，系统当场蓝屏崩溃**，比尔·盖茨只能尴尬地圆场：“这正是我们还没正式发布它的原因。”

![Windows 98 USB 即插即用蓝屏名场面](images/shot_00_46_30.avif)

从系统原理来看，这次蓝屏正是热插拔复杂链路的缩影：外设插入 -> 总线产生中断通知操作系统 -> 操作系统轮询总线发现新设备 -> 自动加载并初始化对应的内核驱动——而驱动程序一旦存在微小的时序竞态或 Bug，由于它直接运行在内核态，整个系统便瞬间崩溃。正是吃尽了这类苦头，直到 Windows 7 时代，微软才痛下决心彻底重构了整个驱动子系统。

### 5.4 PCIe 与 CXL：高速直连与数据中心内存解耦

*(参考时间: 00:47:30)*

在当今的计算机架构中，**PCIe（PCI Express）** 总线享有至高无上的“CPU 直连”特殊待遇：

- **PC 平台**：Intel/AMD CPU 规格书会明确标注提供多少条 **PCIe lanes**（如 40 条），其中 16 条分给显卡、4 条分给 NVMe 固态硬盘，CPU 直接负责维持内存一致性（Cache Coherence）；
- **ARM SoC 平台**：内存与 PCIe 控制器则共同挂载在芯片内部同一条高速互连总线上，由总线负责一致性协调。

PCIe 总线强悍到什么程度？以 **PCIe 6.0 x16** 为例，其双向/单向峰值带宽高达 **128 GB/s**（足以喂饱 **800 Gbps** 的恐怖网卡）；它自带高速 DMA 和 **MSI（Message-Signaled Interrupts，消息信号中断）**；甚至在物理供电上，单个 PCIe 插槽默认提供 **75W** 供电（这也是为什么高性能显卡需要额外接 6-pin、8-pin 电源线）。因此，今天几乎所有高速设备——FPGA、显卡、万兆/百G 网卡、NVMe SSD、USB 桥接器——全部直插在 PCIe 总线上。

理解了这一点，你就能看懂日常打游戏时的一个现象：为什么有些大型 3A 游戏加载时读条那么慢？往往不是 GPU 算初始画面有多慢，而是系统必须把海量高清材质贴图从硬盘读出来，再经由总线上的 DMA 源源不断地搬运进显存里——所以换一块高速 NVMe SSD，加载读条就会快非常多。

而基于 PCIe 物理层，数据中心领域近年来还诞生了一种更加“离谱”的新协议——**CXL（Compute Express Link）**，它包含三个子协议：`CXL.io`、`CXL.cache` 和 `CXL.memory`。

![PCIe 6.0 与 CXL 架构演进](images/shot_00_50_30.avif)

CXL 3.0 的野心彻底打破了传统的 Canonical Device 边界：**它允许设备（GPU、NPU、甚至另一台服务器上的内存条）直接跨总线与主机共享同一片可寻址内存**。这催生了 **Disaggregated Datacenter（资源解耦数据中心）**：
- 一台服务器本地只需要配置少量低延迟内存；
- 远端通过高速网络与 CXL 挂着一个共享的巨大内存池（例如给进程 `malloc` 分配出 4 TB 的地址空间）；
- 命中本地缓存/内存时飞快，访问远端内存时则经历几百纳秒的往返延迟。

正如 jyy 在上节课说的：走进真实的大型系统后，你会发现教科书上的传统 Memory Hierarchy 正在被彻底颠覆；真正能留下来指引你诊断问题的，只有这些最底层的硬件与通信基本原理。

## 6. 程序视角的 I/O 设备与设备驱动程序

*(参考时间: 00:52:58)*

### 6.1 为什么应用程序不能直接访问设备寄存器？

前面五节都是站在 **CPU 与硬件的视角**看 I/O 设备——是一堆寄存器和总线。但作为应用层程序员，操作系统绝不允许应用程序直接去读写总线或设备寄存器。原因很简单：

$$\text{直接访问} \rightarrow \text{多程序共享} \rightarrow \text{必须同步} \rightarrow \text{写出并发 Bug}$$

比如两个进程同时想用同一台物理打印机：打印机一次只能执行一个打印作业，如果让应用程序自己去写端口寄存器、自己互相协调排队，只要忘了同步（发生 Data Race），你写的数据覆盖我写的数据，最后打出来的全是一堆乱码废纸；更严重的情况下，让程序员手工同步硬件甚至会写出“伤人性命的并发 Bug”。

转念一想：**CPU 和物理内存本身不也是“I/O 设备”吗？**（CPU 取指写内存，内存通过 load/store 实现输入输出。）既然操作系统能够把 CPU 虚拟化成进程/线程、把内存虚拟化成虚拟地址空间，那**其他所有 I/O 设备自然也可以被操作系统虚拟化！**

![程序视角下的设备虚拟化与共享冲突](images/shot_00_54_00.avif)

### 6.2 Everything is a File 与 `struct file_operations`

*(参考时间: 00:54:33)*

于是，UNIX 祭出了那句经典哲学：**Everything is a file**——把 `/dev` 目录下的每一个设备都虚拟化为一个实现了文件操作接口的**“操作系统对象”**。无论底层是串口、磁盘还是虚拟设备，应用层一律用熟悉的 `open`、`read`、`write`、`mmap`、`flock`（加锁互斥）来访问。

在 Linux 内核源码中，这份“抽象契约”就定义在庞大的 `struct file_operations` 结构体里：

```c
struct file_operations {
    struct module *owner;
    loff_t (*llseek) (struct file *, loff_t, int);
    ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
    ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
    ...
};
```

![struct file_operations 与内核驱动翻译层](images/shot_00_57_40.avif)

这就解释了大家常说的**设备驱动程序（Device Driver）**到底是什么：

- **没有驱动时会发生什么？** 比如刚装好系统、还没装显卡驱动时，操作系统其实不知道如何操作这台复杂显卡上的 DMA、3D 渲染管线或 CUDA 核心。为了不让你面对彻底的黑屏，所有显卡出厂都支持一个“自降身份”的兜底模式——把自己假装成 8086 时代古老的 **标准 VGA 显示器**（一块直接供写入 RGB 颜色像素的大数组 **Framebuffer**）。操作系统用通用基础驱动也能点亮屏幕，只是拖一下鼠标都会觉得卡顿滞后，直到加载了专属显卡驱动，才能释放完整的高性能。
- **驱动程序的本质就是“翻译器”**：它是一段普通的内核代码，负责把上层应用程序发来的文件操作（`read`/`write`/`mmap`），**“翻译”成底层硬件寄存器能听懂的命令、轮询等待或中断处理流程**；对于实在没法虚拟化的硬件（如裸 GPIO），则直接透传寄存器访问；而对于复杂设备，操作系统还可以对其做大量“二次开发”，例如把字节序列式的磁盘（如树莓派的 `mmcblk` SD 卡或 PC 的 NVMe 盘）进一步封装成支持树状目录和权限共享的文件系统。

举个极简的内核驱动例子：Linux 中著名的“数据黑洞” **`/dev/null`**。在内核源码里，它的 `read` 函数直接返回 `0`（永远读不出任何数据），它的 `write` 函数什么硬件也不碰，直接把传入的字节数 `count` 原封不动作为返回值返回（假装全部写入成功，实则丢弃所有数据）。

### 6.3 实战：自己实现一个“核弹发射器”驱动（launcher）

*(参考时间: 01:00:35)*

理解了驱动程序只是实现了 `struct file_operations` 的一段内核代码后，我们自己也能动手写一个。课堂上，jyy 兑现了开篇的承诺，现场演示了一个模拟的**核弹发射器驱动（launcher）**——它虽然是在内核日志里打印发射信息，但原理上只要在对应的内核函数里顺手给某个内存映射的 GPIO 继电器寄存器写一个高电平，就真的能触发物理世界的动作。

在这个驱动设计中：
- 模块加载初始化时，在 `/dev` 下注册对应的字符设备节点（退出时清理注销）；
- **读操作（`launcher_read`）**：向用户态拷贝返回一条警示字符串 `"This is dangerous"`（实际场景中可用来读取发射井传感器状态）；
- **写操作（`launcher_write`）**：可不能像开关 LED 灯那样写个 `1` 就发射！驱动中用 `memcmp` 对写入的数据进行密钥校验（现实中还会有双钥匙同时旋转、硬件防误短路冗余检查等），密码错误则在内核日志报错 `"Incorrect secret, cannot launch"`（可联动点亮红灯），校验通过才会触发发射。

jyy 还特别提到一个工程时代变化：以前写内核模块很麻烦，内核 API 经常变动，他以前的旧代码在新版本内核上直接编译报错了——这次他直接用 AI **Vibe Coding** 修复了兼容性，几分钟就编出了可用的 `.ko` 模块：

1. 使用 `insmod` 将驱动模块加载进内核；
2. 用 `ls -l` 查看 `/dev` 下新出现的设备节点，第一列权限标识为 `c`（Character device，字符设备）；
3. 直接用 `cat` 读取该设备节点——`cat` 底层调用 `open` 和 `read`，内核将其转发至 `launcher_read`，终端立刻打印出 `"This is dangerous"`；
4. 用普通写入传一个错误密码，内核日志（`dmesg`）打印密码错误警告；随后运行硬编码了正确密码的用户态 `launch` 程序（`open` + `write`），内核日志里便成功印出了“核弹已发射”的消息！

![核弹发射器驱动加载与终端测试演示](images/shot_01_04_40.avif)

## 7. `ioctl` 与真实设备的复杂性

*(参考时间: 01:05:45)*

### 7.1 为什么 `read`/`write` 不够用？`ioctl` 的诞生

看着刚才用 `read`/`write` 搞定的核弹发射器，你可能会觉得 `struct file_operations` 真是优雅极了——但细想一步就会觉得不对劲。

`read`、`write`、`mmap` 这些文件 API 的基本假设是：**设备是一个字节流（如终端）或字节序列（如磁盘）**，它们对应了 Canonical Device Model 中的 **Data 寄存器**。然而现实中的硬件远不止传输数据：

- 一台几十万的大型打印机：除了接收打印文档，还有**卡纸恢复、喷头清洁、双面/自动装订、紧急停机**；如果硬用 `write` 往数据流里塞控制字符（像终端的 ANSI Escape Code 那样），极其别扭且容易与二进制打印数据混淆；
- 机械键盘：除了按键输入，还有**RGB 跑马灯控制、宏编程配置、重复率调整**；
- 硬盘：需要查询 **SMART 健康状况、控制硬件缓存开关**；
- 终端（TTY）：需要调整**窗口行列大小、切换缓冲模式**（这也是为什么 `libc` 能“智能”判断标准输出连着终端时启用行缓冲、连着文件时启用全缓冲）。

于是，UNIX 必须提供一个专门用于传递“非数据”控制指令的系统调用——**`ioctl`（Input/Output Control）**。Linux 手册页这样定义它：

> The `ioctl()` system call manipulates the underlying device parameters of special files. In particular, many operating characteristics of character special files (e.g., terminals) may be controlled with `ioctl()` requests. The argument `fd` must be an open file descriptor.
>
> Arguments, returns, and semantics of `ioctl()` vary according to the device driver in question.

![ioctl 系统调用与非数据控制需求](images/shot_01_08_15.avif)

`ioctl` 的工作方式堪称“简单粗暴”：操作系统总线和 VFS 层根本不知道未来厂商会造出什么奇奇怪怪的设备（比如新 GPU、GPU+FPGA 联合体或者核弹发射器），因此 **`ioctl` 的参数是以“完全不加解释”的方式，直接把用户态传来的自定义结构体指针透传给对应的设备驱动程序**。只有硬件厂商自己写的配套用户态软件（例如鼠标自带的宏配置程序）和它自己写的内核驱动程序，才彼此心照不宣地知道那个指令编号和结构体里每个字段是什么意思。

回过头来看，刚才的核弹发射器如果用 `ioctl` 来查询状态和发送发射密码，其实比滥用 `read`/`write` 更加地道和规范。

### 7.2 堆叠的“💩山”与隐藏规范（Hidden Specifications）

*(参考时间: 01:11:28)*

这也就造就了 `ioctl` 成为整个 UNIX 世界中一块巨大的“**堆叠的 💩 山**”。

这并不是 UNIX 设计者偷懒，而是**物理设备的复杂性是无法凭空消除的**——硬件“就是有那么多功能”。比如 NVIDIA 每推出一代新 GPU，就要多出一堆开关（譬如允许应用开启或关闭 DLSS），每一个新开关最终都要通过 `ioctl` 送进驱动；甚至连 `cudaMemcpy` 把主机内存的 buffer 搬去显存，也是先由用户态通过 `ioctl` 把 buffer 地址交给内核驱动，再由驱动去配置 GPU 的 DMA 引擎完成的。

![ioctl 隐藏规范与系统复杂度示意图](images/shot_01_12_30.avif)

这些海量的 `ioctl` 加上 `procfs` 里的上万个伪文件，共同构成了 UNIX 沉重的工程负担——**复杂的 Hidden Specifications（隐藏规范）**：

- 表面上看，Linux 系统调用好像只有区区 300 多条，好像写一个系统调用兼容层并不难；
- 当年微软做 **WSL 1（Windows Subsystem for Linux）** 时，采用了一个极其天才的架构：每个 Linux 进程在底层就是一个原生 Windows 进程，每次触发 Linux 系统调用就由 Windows 内核悄悄拦截翻译并模拟执行；
- 但就是因为 `ioctl` 和 `procfs` 里藏着数以万计没有写进 POSIX 标准的设备隐藏细节，使得从工程上做到 100% 兼容几乎不可能。最终微软不得不放弃了纯系统调用翻译路线，在 **WSL 2** 里直接启用了轻量级虚拟机并内置完整的 Linux 内核，这才实现了彻底的生态兼容。

### 7.3 极致案例：通过 `/dev/kvm` 启动虚拟机

*(参考时间: 01:14:08)*

为了展示 `ioctl` 究竟能承载多么庞大复杂的系统功能，jyy 展示了 Linux 下著名的硬件虚拟化设备 **`/dev/kvm`**。

回想学期初大家见过的极简操作系统模拟器 CrazyOS：它用软件死循环单步执行 `rv32ima_step()` 来模拟一条条 RISC-V 指令并拦截系统调用。而 `/dev/kvm` 允许普通用户态进程仅凭 `open` 和一连串 `ioctl`，直接调用 CPU 的硬件虚拟化能力：

1. **创建虚拟机与分配内存**：`open("/dev/kvm")` 后，调用 `ioctl(kvm_fd, KVM_CREATE_VM, ...)` 在内核里创建一台虚拟机；接着在用户进程里 `mmap` 分配一段内存（比如 128 MB），把 guest 代码和数据放进去，再用 `ioctl(vm_fd, KVM_SET_USER_MEMORY_REGION, ...)` 把这段进程内存划给虚拟机作为物理内存；
2. **创建与初始化虚拟 CPU**：通过 `ioctl` 创建 VCPU（甚至多个 VCPU），并用 `ioctl` 设定它的初始寄存器状态；
3. **运行与 VM Exit 交接**：当用户程序执行 `ioctl(vcpu_fd, KVM_RUN, 0)` 时，奇迹发生了——当前线程直接进入虚拟化 CPU 状态，**在硬件上全速连续执行客户机代码，甚至可以直接执行关中断等特权指令**，宿主机内核完全不干涉！直到客户机执行了一条它无权独自完成的敏感操作（例如虚拟机没有任何真实外设，却尝试访问 MMIO 进行 I/O、触发 `hypercall` 或关机 `shutdown`），硬件就会触发一次 **VM Exit**，控制权立刻退回到用户态的 `ioctl` 返回处，用户态代码检查 `exit_reason`（如 `KVM_EXIT_MMIO`），模拟完这次虚拟 I/O 并塞回返回值后，再次循环调用 `KVM_RUN` 继续运行。

![KVM Device 用户态代码与 ioctl 交互演示](images/shot_01_16_30.avif)

```mermaid
stateDiagram
    [*] --> UserSetup: "open(/dev/kvm) & KVM_CREATE_VM"
    UserSetup --> MemVCPU: "ioctl 设置内存区域与 VCPU 初始寄存器"
    MemVCPU --> GuestRunning: "ioctl(KVM_RUN) 切换至硬件虚拟化执行"
    GuestRunning --> GuestRunning: "高速执行普通指令与客户机特权指令"
    GuestRunning --> VMExit: "触发 MMIO / Hypercall / Shutdown"
    VMExit --> UserHandle: "控制权返回用户态，检查 exit_reason"
    UserHandle --> GuestRunning: "模拟虚拟 I/O 后再次调用 KVM_RUN"
    UserHandle --> [*]: "KVM_EXIT_SHUTDOWN 结束运行"
```

整整一个现代硬件虚拟化子系统，就这样被严严实实地塞进了 `ioctl` 这一个系统调用的背后（当然，这门课考试不会考 KVM 的具体 API 细节，大家只需体会其设计思想）。

### 7.4 真实设备全链路实战：UVC 摄像头与 GPU 渲染栈

*(参考时间: 01:20:00)*

最后，jyy 用手头的 UVC 显微镜摄像头把“应用程序 -> 系统调用 -> 驱动程序 -> 硬件”的完整链路串了起来：

他只花了 5 分钟让 AI **Vibe Coding** 写出一个基于 Linux **V4L2（Video for Linux 2）** 子系统的 C 语言抓拍程序 `snapshot`。现场运行后，程序成功从显微镜摄像头抓取了一帧画面并保存为 `capture.jpg`——画面虽然因为非标准山寨设备的 JPEG 数据兼容性有点小瑕疵，但依然清楚地拍到了他键盘 `Caps Lock` 按键上的字母 **"A"**。

![V4L2 摄像头抓拍结果（Caps Lock 字母 A）](images/shot_01_21_05.avif)

jyy 借此强调了一个非常宝贵的工程习惯：**不要用 AI 写完代码、作业能跑就交差了事，一定要利用我们在操作系统课上学过的工具反过来透视它**。他让 AI 调用 `strace` 追踪刚才 `snapshot` 程序执行的全部系统调用，并自动整理成一张清晰的时序图：

1. `open("/dev/video0")` 打开设备节点；
2. 连续执行一长串 `ioctl` 查询能力与协商格式（如 `VIDIOC_QUERYCAP` 询问支持哪些分辨率、帧率与像素模式，`VIDIOC_S_FMT` 敲定传输格式）；
3. 申请并 `mmap` 映射 4 块环形视频缓冲区到进程地址空间，通过 `ioctl` 告诉内核驱动“缓冲区已就绪，有新帧请直接送入这些地址”；
4. 开启视频流（`VIDIOC_STREAMON`），与设备驱动构成一个标准的**生产者-消费者队列**，用 `ioctl` 出队等待一帧图像就绪，最后调用 `write` 把图像数据写入 `capture.jpg`。

![strace 追踪 V4L2 摄像头系统调用时序图](images/shot_01_22_30.avif)

```mermaid
sequenceDiagram
    participant App as "用户态程序 (snapshot)"
    participant V4L2 as "内核驱动 (V4L2 / uvcvideo)"
    participant Cam as "USB 摄像头硬件"
    App->>V4L2: "open(/dev/video0)"
    App->>V4L2: "ioctl (VIDIOC_QUERYCAP / S_FMT 等协商格式)"
    V4L2->>Cam: "通过 USB 总线协商参数"
    App->>V4L2: "ioctl (REQBUFS) + mmap 映射 4 块缓冲区"
    App->>V4L2: "ioctl (VIDIOC_QBUF / STREAMON) 启动采样"
    Cam-->>V4L2: "逐帧写入图像数据至缓冲区"
    App->>V4L2: "ioctl (VIDIOC_DQBUF) 取出就绪帧"
    App->>App: "write() 保存为 capture.jpg"
```

你会发现，Linux 的 V4L2 摄像头子系统根本不是用 `read`/`write` 传输视频帧的，而是完全靠 `mmap` 共享内存配合 `ioctl` 控制队列来完成的。现代 **GPU 图形栈**也完全遵循相同的套路：

- 应用程序通过 `mmap` 把内存区域交给设备驱动；
- 通过 `ioctl` 向硬件按响“**Doorbell（门铃）**”提交命令，唤醒空闲的 GPU 加载并执行渲染任务；
- 上层生态只是在这个核心之上层层封装：最底层是内核的 **Linux DRM（Direct Rendering Manager）** 模块，往上是封装 `ioctl` 的用户态库 **libdrm**，再往上是实现 OpenGL / Vulkan 标准的 **Mesa** 图形库，最终才呈现给游戏和图形应用。

### 7.5 总结与延伸：树莓派 USB OTG 与设备的本质

*(参考时间: 01:25:20)*

这就是计算机 I/O 设备的全部真相。应用程序调用的每一个系统调用——不管是 `read`、`write`、`mmap` 还是复杂的 `ioctl`——在操作系统内核里兜了一大圈之后，**最终都一定会落回到总线上某个设备寄存器的读与写**。整个世界没有任何神秘之处，只要从最简单的那颗 LED 灯一路推演过来，就全通了。

临近下课，jyy 还抛出了一个极客玩法作为思维延伸：树莓派的 USB 接口不仅能当主机（Host）插 U 盘或鼠标，还支持 **USB OTG** 模式——**让树莓派把自己“伪装”成一个 USB 设备**。既然一切本质上只是寄存器与总线协议的约定，你完全可以连一根 USB 线把树莓派插到另一台电脑上，写段程序把寄存器伪装成一台标准 USB 键盘或鼠标，通过软件不断向电脑发送“按下 `A` 键”或精准移动鼠标的信号——换言之，从底层原理出发，你甚至能做出一个操作系统完全无法从软件层甄别的**硬件级游戏外挂**。

**本讲核心要点（Takeaways）**：输入/输出设备可以说是五花八门，你也看到越来越多的设备上甚至“自带电脑”。但无论如何，操作系统都把它们抽象成一个可以读写、可以控制的，实现了 `struct file_operations` 的文件（操作系统对象）。

## 附：官方参考与延伸阅读

1. **GPIO LED 演示代码**（第 3.1 节）：https://jyywiki.cn/OS/demos/persistence/gpio-led
2. **CalComp 绘图仪软件参考手册**（第 4.1 节）：https://jyywiki.cn/OS/manuals/CalComp-Software-Reference.pdf
3. **IPP（Internet Printing Protocol, RFC 8011）规范**（第 4.2 节）：https://www.rfc-editor.org/rfc/rfc8011
4. **PostScript 演示示例**（第 4.2 节）：https://jyywiki.cn/OS/demos/persistence/postscript
5. **Qualcomm Neural Processing SDK for AI（NPU 文档）**（第 5.2 节）：https://docs.qualcomm.com/nav/home/index_SNPE.html
6. **Windows 98 USB 即插即用名场面视频**（第 5.3 节）：https://jyywiki.cn/OS/img/win98-scanner.mp4
7. **设备驱动程序演示：核弹发射器（launcher）**（第 6.3 节）：https://jyywiki.cn/OS/demos/persistence/launcher
8. **KVM Device 示例（`/dev/kvm`）**（第 7.3 节）：https://jyywiki.cn/OS/demos/persistence/kvm
9. **WebCam（UVC / V4L2）抓拍示例**（第 7.4 节）：https://jyywiki.cn/OS/demos/persistence/webcam
10. **延伸阅读教材**：*Operating Systems: Three Easy Pieces*，第 36 章 — *I/O Devices*

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
