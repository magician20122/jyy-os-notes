# 19 - 协程、Goroutine、异步编程

- **课程**：南京大学《操作系统原理》2026 春季学期
- **讲师**：蒋炎岩 (jyy)
- **课程主页**：[https://jyywiki.cn/OS/2026/](https://jyywiki.cn/OS/2026/)
- **官方讲义**：[https://jyywiki.cn/OS/2026/lect19.md](https://jyywiki.cn/OS/2026/lect19.md)
- **原视频**：[https://www.bilibili.com/video/BV1dVRdBpEze/](https://www.bilibili.com/video/BV1dVRdBpEze/)
- **版权声明**：CC BY-NC 4.0，署名归南京大学蒋炎岩

## 目录

1. [一、课程回顾与实验收尾：从计算图到 `malloc`/`free`](#mallocfree)
2. [二、线程的代价：为什么线程不是免费的](#_2)
3. [三、方案一：线程的轻量化——从协程到 Goroutine](#goroutine)
4. [四、方案二：描述计算图——前端世界、Promise 与异步编程](#promise)
5. [附：官方参考与延伸阅读](#_3)

## 一、课程回顾与实验收尾：从计算图到 `malloc`/`free`

*(参考时间: 00:00:00)*

在前面的几节课中，课程围绕“如何编写各类并发程序”以及“如何应对并发 Bug”做了大量展开。在这个过程中，我们反复引入了一个非常核心的概念——**计算图（Computation Graph）**。到了今天这节课，大家终于能将前面几周铺垫的多线程并发知识串联起来，看清现代软件世界（无论是数据中心里的后端服务，还是每个人每天都在使用的网络浏览器）在并发编程模型上究竟是如何演进与实现的。

![开场回顾：计算图、并行算法与并行数据结构](images/shot_00_00_45.avif)

### 1.1 并行算法、局部性与真实世界中的 Workload

上一节课讲到了并行算法，尤其是 Mandelbrot Set 那种“天然并行（Embarrassingly Parallel）”的问题；同时也讨论了并行数据结构的设计——例如并行哈希表实现起来非常棘手，而采用 **Sloppy Counter** 的思路，允许一定程度的延迟，尽可能把计算留在线程本地（thread-local），就能让程序在多核环境下真正 Scale Up。

在并发实验里，还有一项与大家息息相关的任务，就是多线程安全的 `malloc` 和 `free` 实现。做性能调优时，“一把大锁保平安”固然能通过几个简单测试用例，但在高压的 Hard Test Case 下必然受挫。面对这种情况，在保证正确性的基础上，务必牢记高德纳（D. E. Knuth）的名言：

> “Premature optimization is the root of all evil.”（过早优化是万恶之源。）

如果只是拍脑袋想当然地去优化，结果往往与预期南辕北辙。甚至有同学在群里反馈“让 GPT-5 帮我修性能问题，结果还是过不了测试”。这里要提醒一点：如今的大语言模型已经被强化学习调教成了“彻头彻尾的舔狗”——只要你给它的指令前提不对，它就会强行顺着你的错误方向往下写，因为顺从用户的 Prompt 正是它获得高 Reward 的方式。

因此，**脱离 Workload 做优化就是耍流氓**。在性能优化之前，必须先搞清楚实际系统面对的究竟是什么样的负载分布：

- **算法课与系统课的思维差异**：算法和数据结构课程总是盯着最坏情况（Worst Case），要求无论输入怎样都能保证 $O(1)$、$O(n)$ 或 $O(n \log n)$ 的上界；而实际系统面对的输入（例如内存分配/释放序列、集合的插入/删除序列）通常服从现实物理世界中的某种概率分布。系统设计首要的目标是在这个**真实分布**下表现得尽可能好。
- **不能忽视恶意最坏情况（Adversarial Worst Case）**：尽管日常看重平均分布，但如果最坏情况坏到指数级，就会给攻击者留下 **拒绝服务（Denial of Service, DoS）** 的机会。例如曾经长期支撑互联网核心的 `Apache httpd` 就出现过著名的哈希表复杂度攻击漏洞：HTTP 请求可以携带 `?a=b&c=d` 这样的查询参数，这些键会被插入哈希表中；攻击者只要精心构造大量哈希碰撞到同一个桶（Bucket）的字符串，就能把服务器拖入极慢的状态。

### 1.2 从观察出发：`malloc()` 的对象大小规律与 Slab 分配

*(参考时间: 00:04:00)*

在考虑优化 `malloc()` 之前，直觉可能会认为“所有 `malloc(size)` 都差不多，只是传入一个整数罢了”。但仔细观察实际程序的行为，不同大小的对象截然不同：

![malloc() 的负载观察与对象大小分类](images/shot_00_04_05.avif)

1. **大对象的访问密度定律**：如果你向系统申请了一个 1 MB、10 MB 甚至 100 MB 的大对象，它通常是一个需要扩容的哈希表（比如装不下时按 1.5 倍 Resize），或者是一块映射磁盘文件、维护系统全局状态的大缓冲区。这意味着**大对象分配后，对其的读写次数应当远大于它的大小**。假如申请了 100 MB 内存，只读写了几个字节（或者开了百万级哈希表只存了三个元素）就 `free` 掉，这本身就是一个 Performance Bug——程序本就应该换用 `set` 或 `map` 等更紧凑的数据结构。
2. **核心推论：越小的对象，创建/分配越频繁，生命周期往往越短**：
   - **小对象**：临时字符串、局部辅助节点等，创建与销毁极为频繁，生命周期可长可短；
   - **中对象**：容器、拼装完成的 HTTP 请求或响应对象等，生存周期相对更长；
   - **大对象**：巨型容器、全局状态表或分配器本身，往往长期驻留在内存中。

基于这一观察可以得出一个极有价值的工程结论：**只要管好小对象，性能就解决了一大半**。小对象分配与回收的可扩展性（Scalability）才是真正的核心瓶颈；至于大对象，直接交由 `mmap()` 向操作系统申请（正如 `glibc` 所做的那样）即可。

这和之前优化 `sum++`（用 `list_append` 想象成一个本地缓存列表，定时归并到全局结构）的哲学如出一辙：**把计算尽量留在线程本地，严格区分 Fast Path 与 Slow Path**。

```mermaid
graph TD
    A["调用 malloc(size)"] --> B{"判断对象大小"}
    B -- "大对象 (如 > 1MB)" --> C["Slow Path: 加锁 / 直接调用 mmap() 分配"]
    B -- "小对象" --> D["查找线程本地对应大小的 Slab (如 16B / 32B 桶)"]
    D --> E{"本地 Free List 是否有空闲块?"}
    E -- "有 (Fast Path)" --> F["加线程本地锁 -> O(1) 弹出链表头块 -> 解锁返回"]
    E -- "无 (Slow Path)" --> G["加全局锁申请新 Slab 并切分 -> 挂载到本地 Free List"]
```

具体到 **Segregated Lists（分级空闲链表 / Slab 分配器）** 的设计上：

- **分配策略**：将申请来的一块较大内存（Slab，例如 4 KB、8 KB 乃至实验里宽松一些的 1 MB）按固定尺寸切分成等大的小块——比如 16 字节切一串、32 字节切一串——并用空闲链表（Free List）串接起来。
- **Fast Path**：每个线程（或每个 CPU）本地持有若干不同尺寸规格的 Slab。由于绝大多数临时小对象（如拼装 HTTP 响应的临时字符串）都是由本线程分配、本线程释放，每次分配或 `free` 只需要先找到对应大小规格的桶，对本地 Slab 上锁并做一次 $O(1)$ 的链表弹出/插入即可。这好比线程 `T1` 自己专属桌子上放着一把钥匙，绝大多数时候只有 `T1` 会去拿，只有在 `T1` 把对象跨线程转交出去并由别的线程 `free` 时才会有锁竞争（甚至类比 Sloppy Counter，连全局读者都不需要）。
- **Slow Path**：只有当本地某个规格的 Slab 耗尽时，才加全局大锁向系统批量要一块新的 Slab（或直接 `mmap()`）。

![Segregated Lists (Slab) 分配与 O(1) 回收示意](images/shot_00_08_30.avif)

早在 1964 年，Segregated Free Lists 就已经提出了；而在 1995 年，Paul R. Wilson 等人发表了经典的长篇综述论文 [*Dynamic Storage Allocation: A Survey and Critical Review*](http://jyywiki.cn/OS/manuals/malloc-survey.pdf)。建议大家在 AI 的辅助下（比如丢给 AI 助手一点点梳理）读一读这篇论文，体会什么才是真正扎实的工程研究：

> “Understanding real program behavior still remains the most important first step in formulating a theory of memory management. Without doing that, we cannot hope to develop the science of memory management; we can only fumble around doing ad hoc engineering, in the too-often-used pejorative sense of the word. At this point, the needs of good science and of good engineering in this area are the same—a deeper qualitative understanding. We must try to discern what is relevant and characterize it; this is necessary before formal techniques can be applied usefully.”

![1995 年内存分配综述论文与工程方法论](images/shot_00_11_45.avif)

像 OSTEP 这样优秀的教材能帮我们建立概念骨架，但如果只看教材，很容易误以为现实世界就那么简单。现实的计算机系统极其“内卷”——只要一个问题有实际价值，人们就会把它打磨到极致。因为在计算机系统里，性能就是真金白银：如果你能通过分配器或编译器优化让全业务性能提升 10%，对于拥有上百万台服务器、上百万颗 CPU 的公司来说，节省下来的机器成本甚至相当于裁减大量人力的开销。

---

## 二、线程的代价：为什么线程不是免费的

*(参考时间: 00:13:24)*

既然性能如此重要，我们自然希望充分利用多处理器实现并行；但回过头看，之前我们在代码里只需 `#include "thread.h"`、调用 `spawn()` 就能轻松拉起多线程，这很容易让人产生一种错觉——仿佛线程是免费的。

事实远非如此。**每一个操作系统线程都在悄悄消耗大量资源**：

1. **内存开销**：首先，每个线程都需要独立的用户态栈（Linux 下默认栈空间预留高达 8 MB；虽然采用按需分配，不会立刻把 8 MB 物理内存全占满，但栈顶附近依然要消耗实打实的内存），在进程地址空间里用 `pmap` 就能一块块看到这些线程栈。
2. **内核数据结构与 `/proc/[pid]/` 的投射**：大家在做 `pstree` 实验时可能注意过，`/proc/[pid]/` 目录下有很多文件（如 `cmdline`、`environ` 等），某些线程对应的目录平时在列表里被隐藏了，但你依然能 `cd` 进去并 `read` 出内容。本质上，`/proc/[pid]/` 下的所有文件都是操作系统内核为进程/线程维护的数据结构在文件系统中的投射。除此之外，系统里还有全局维护的数据结构，例如每个线程都要分配并循环复用的 PID / TID 号。
3. **上下文切换开销**：如果 CPU 数量少于可运行线程数，无论是时间片耗尽触发的中断，还是线程执行 `read` 遇到无数据而阻塞，切换线程都必须陷入操作系统内核走一圈——把当前 CPU 唯一那组寄存器保存下来，再把另一个线程的寄存器状态恢复到 CPU 上。这些全都是额外的指令与时间成本。

![通过 /proc/[pid]/ 观察线程与内核数据结构](SCREENSHOT:00:14:20)

### 2.1 实证测量：Linux 下一个线程究竟占多少资源？

教了这么多年操作系统，以前课堂上甚至很少直接抛出这个问题：“Linux 下的一个线程到底要占用多少资源？”过去人们不测它，往往是因为本能地觉得“写脚本统计各种内核指标太麻烦，收益又不明确”；但在今天有了 AI 的时代，只要你能提出好问题，让 AI 写实验代码、做交叉验证（Cross-check），探究任何底层事实的成本都降到了极低。

我们可以通过 [thread-cost 实验](https://jyywiki.cn/OS/demos/concurrency/thread-cost) 来实测：写一个最简单的程序（函数体几乎不主动申请额外内存），根据命令行参数 `N` 创建 `N` 个线程，在创建前后采集系统内各类可用资源的状态变化，将差值除以线程数量即可估算单线程的资源占用。

![测量 Linux 单线程资源占用的实验设计](images/shot_00_17_05.avif)

在创建 1000 个最简线程的实测中，算出来每个线程大约要消耗 **16.9 KB** 的内核与内存资源（当你只创建一个线程时很难察觉，但批量创建上千上万个时，内核数据结构的增长就会清晰显现；而如果继续尝试创建 10000 个线程，在内存受限的环境下甚至会直接创建失败）。

![实验结果：每个线程约占用 16.9 KB 资源](images/shot_00_18_33.avif)

### 2.2 理想与现实的冲突：我们想要“随时随地”的并行计算

*(参考时间: 00:20:11)*

回想我们的理想模型：**计算图**。如果能把程序随心所欲地拆成计算图，每个节点只管写一个计算函数，然后毫无顾忌地并发出去——在 Mandelbrot Set 的例子中，如果图像有 100 万个像素块就拆出 100 万个节点，系统自动帮我们调度好且几乎没有额外开销——那该多美妙！

![理想中的计算图并行映射](images/shot_00_21_05.avif)

可现实是：**启动一个操作系统线程的代价，远远大于一次普通的函数调用**（一条 `call` 指令而已）。为了不让线程开销逼着程序员手动去做繁琐的粒度切分（比如小心翼翼地估算要切 4 份还是 8 份），计算机科学家和工程师们沿着两条截然不同的道路展开了探索：

![降低并发代价的两种方案：轻量化线程 vs 异步编程](images/shot_00_23_25.avif)

1. **方案一：线程的轻量化（Approach I）**
   - 核心思路：保持 `spawn` 和 `join` 这套大家早已熟悉的多线程编程心智模型不变，想办法把 `spawn` 和 `join` 的代价压低到接近普通函数调用的水平。代表技术：**Coroutine（协程）**、**Goroutine** 等。
   ```c
   t1 = spawn(f); t2 = spawn(g); t3 = spawn(h);
   join(t1); join(t2); join(t3);
   ```
2. **方案二：异步编程 / 直接描述计算图（Approach II）**
   - 核心思路：C 语言等传统语言是沿袭 Fortran、Pascal 等顺序执行时代的遗产设计的，语言本身根本没有“描述计算图”的原语。既然如此，不如直接改变程序的执行模型，让代码原生支持描述并行/并发的计算图，把任务（Job）丢进队列再等待完成。代表技术：**Promise / Future**、**`async` / `await`** 等。
   ```c
   j1 = enqueue_job(f); j2 = enqueue_job(g); j3 = enqueue_job(h);
   wait_job_complete(j1); wait_job_complete(j2); wait_job_complete(j3);
   ```

---

## 三、方案一：线程的轻量化——从协程到 Goroutine

*(参考时间: 00:25:29)*

先走进第一条看似疯狂的路线：**如果操作系统完全不提供 `pthread`、没有 `pthread_create`、也没有 `mutex_lock`，我们还能不能在用户空间自己实现 `spawn` 和 `join`？**

### 3.1 在用户空间实现“线程”：无栈与有栈协程

答案是肯定的，甚至在 Python 这样高级的语言里，不用任何操作系统线程 API，单靠 **Generator（生成器）** 机制就能在一个 OS 线程里同时维持 100 万个“执行流”：

```python
threads = [T_worker(i) for i in range(1000000)]
while True:
    random.choice(threads).send(None)
```

![Python Generator 实现 100 万个用户态“线程”](images/shot_00_26_20.avif)

设想 `T_worker` 内部是一个无穷无尽的 `while True` 死循环（`i = 0; i += 1`），每次循环体里调用一次神奇的 `yield` 关键字。按顺序程序的逻辑，调用一个死循环函数就再也出不来了；但有了 `yield`，执行流一碰到它，就会把当前函数的运行时状态原封不动地封存起来，并立刻返回给调用方（`send(None)` 处）。下一次调度器再次向同一个 `T_worker` 发送 `send(None)` 时，它又能从上次暂停的那一行接着往下跑。

如果用我们之前学过的 **SimpleC 模型** 来理解，一切就豁然开朗了：

- 普通的单线程 C 程序只有**一个调用栈**，函数调用时栈帧（Stack Frame）向上压入（Push），返回时弹出（Pop），每个栈帧里记录着自己的程序计数器（PC）。
- 多线程的 SimpleC 程序，本质上就是同时存在**多个独立的栈**。
- 当这多个执行流是由操作系统内核借助中断维护时，我们叫它**线程（Thread）**；而如果是在单个进程、单个线程内，靠应用程序自己在用户空间主动 `yield` 切换、并在暂停时不销毁栈帧/状态，我们就可以把它叫做**协程（Coroutine）**——就像在进程内部自己模拟了一个迷你的“合作式操作系统”。

![用 SimpleC 多栈模型理解协程与 yield](images/shot_00_28_40.avif)

实际运行上述 Python 程序时可以看到：前面用 C 语言创建 1 万个系统线程都可能因资源耗尽而失败，而这里一口气创建了 100 万个 `T_worker`，按下回车后几乎只等了一小会儿，终端里就立刻看到编号各异的“线程”（如 `46846` 跑到 `i=1`、`289320` 跑到 `i=2`、`450740` 跑到 `i=3`）开始交替并发输出。唯一的不同在于：它们的切换不是操作系统时钟中断强制抢占的，而是每个协程主动 `yield` 让出的。

![运行 100 万个 Python 协程并发输出演示](images/shot_00_30_35.avif)

这并非 Python 的专利。即使退回到最底层的 C/C++，只要理解了函数调用的本质，也能轻松做到——具体可见 [coroutine 演示项目](https://jyywiki.cn/OS/demos/concurrency/coroutine)：

- **有栈协程（Stackful Coroutine）**：C 程序编译成汇编后，函数调用无非就是 `call` 和 `ret`，CPU 并不关心你的栈内存是从哪里来的。我们完全可以用 `malloc()` 在堆上申请一块独立内存作为协程栈，借助 `setjmp` 保存寄存器现场，再用一条极简的汇编指令（如 `x86-64` 或 `ARM64` 下的 `mov`）把栈顶指针 `sp` 挪到另一块内存，最后 `longjmp` 跳过去——切换全程完全不进入操作系统内核，彻底由进程内的指令序列掌控。只要在自己的 `coroutine_create` 和 `coroutine_entry` 里跑循环并主动 `yield`，就能实现完全相同的多执行流切换（过去南京大学 OS 课程还曾把用 `setjmp`/`longjmp` 实现协程作为实验作业，后来因为难度偏高从必做实验集中移除了）。
- **无栈协程（Stackless Coroutine）**：现代支持 **闭包（Closure）** 的编程语言（如 C++20 引入的 `co_yield`、Python Generator）走的是另一条路。既然闭包本身就能捕获当前作用域的局部变量并存放在堆内存中，那么只要再顺手记下当前的 PC 位置，函数的运行时状态就已经被封存成了一个对象。这类实现不需要为每个协程分配独立的完整调用栈，因此被称为“无栈协程”（代价是嵌套函数调用时的 `nested yield` 实现起来会相当麻烦）。

![C 语言基于 setjmp/longjmp 与栈切换的协程实现](images/shot_00_32_35.avif)

### 3.2 协程的致命缺陷与操作系统的解药：异步 I/O

*(参考时间: 00:36:15)*

虽然用户空间已经成功拉起了 100 万个协程，而且只要 `yield` 足够频繁，就能营造出“雨露均沾”的并发假象；但一旦放弃了中断驱动的抢占式切换，两个致命问题马上就会暴露出来：**只要有一个协程在内核里等，剩下的 999,999 个协程全都得陪着一起干等！**

![协程的两大缺陷：阻塞系统调用与 mutex_lock 死锁](images/shot_00_36_15.avif)

1. **缺陷一：阻塞式系统调用（Blocking I/O）拖垮全局**
   因为整个进程在操作系统眼里其实**只有一个 OS 线程**。如果协程 `T1` 发起了一个普通的 `read()` 系统调用（执行 `syscall` 指令陷入内核），而此时管道或网络套接字里恰好没有数据，操作系统就会让这唯一一个 OS 线程陷入休眠等待。此时 `T1` 根本没有机会再去执行 `yield()`，哪怕旁边的 `T2` 满肚子计算任务急着要跑，也只能跟着一起被挂起。
2. **缺陷二：`mutex_lock` + `yield` = AA 型死锁**
   如果协程之间依然需要同步与互斥，能直接拿操作系统的互斥锁（`mutex_lock`）来用吗？绝对不行！假设当前只有一个 OS 线程，`T1` 调用 `mutex_lock` 把“桌上的钥匙”拿走了，随后执行 `yield()` 切换到 `T3`；接着 `T3` 也尝试去拿同一把锁，发现拿不到，于是 `mutex_lock`（底层经由 `futex`）让这唯一的 OS 线程陷入内核沉睡等待。可原本拿着锁的 `T1` 根本不是一个独立的 OS 线程，它和 `T3` 共享同一个 OS 线程——主线程都睡死了，`T1` 永远不可能再被调度起来释放那把锁！这就是典型的 **AA 型死锁**。

要解决这两个难题，操作系统与编程语言必须协同演化。站在操作系统设计者的视角，解法非常自然：**引入非阻塞与异步 I/O（Asynchronous I/O）**。

- **`O_NONBLOCK` 与 `-EAGAIN`**：查阅 `man 2 open` 手册就会发现一个标志位叫 `O_NONBLOCK`。一旦以非阻塞方式打开文件描述符（fd），`read()` 系统调用就不再与 I/O 完成强绑定：如果有数据，它立刻返回读到的字节数 `nread`；如果没数据，它不再让线程休眠，而是立刻返回一个错误码 `EAGAIN`（`-EAGAIN`，“请稍后再试”）。这样一来，协程只要发现返回 `EAGAIN`，就可以自己主动 `yield()` 让出 CPU 给其他计算协程了！

![O_NONBLOCK 非阻塞 I/O 与 EAGAIN 返回值](images/shot_00_39_50.avif)

- **`epoll`、`eventfd` 与 `timerfd`**：光靠轮询 `EAGAIN` 还不够优雅，Linux 在水面之下还准备了庞大的 I/O 多路复用基础设施（可用 `man -P cat 7 epoll | claude -p Explain` 让 AI 帮你系统梳理）：
  - **`epoll`**：允许程序手里捏着一大把（哪怕 10 万、100 万个）文件描述符，由内核帮忙高效监听；只要其中任何一个 fd 就绪可读写，`epoll` 就会返回通知，避免盲目空转。
  - **`eventfd`、`timerfd`、`io_uring` 等**：操作系统把事件通知、定时器全都抽象成了文件描述符（fd）！因为一切皆为 fd，它们就能统一塞进 `epoll` 里监听。主循环跑着 `epoll`，甚至还能借助 `eventfd` 替代传统的 `mutex_lock` 实现跨协程（甚至跨线程/跨进程）的同步——相当于对一个 fd 做信号量式的 `V` 操作来唤醒等待方，彻底摆脱了 `mutex_lock` 的 AA 型死锁阴影。

![epoll 多路复用与 eventfd / timerfd 机制](images/shot_00_41_50.avif)

```mermaid
graph TD
    A["用户态调度主循环"] --> B["调用 epoll_wait 监听大量 fd (socket / eventfd / timerfd)"]
    B --> C["某些 fd 就绪 (有数据 / 定时器到期 / 事件到达)"]
    C --> D["将对应的就绪协程加入可运行队列"]
    D --> E["从队列取出协程执行"]
    E --> F{"执行非阻塞 read(O_NONBLOCK)"}
    F -- "返回 nread > 0" --> G["协程拿到数据继续计算"]
    F -- "返回 -EAGAIN" --> H["注册 fd 到 epoll 并执行 yield()"]
    H --> A
```

### 3.3 编译器魔法：恭喜你，发明了 Goroutine！

*(参考时间: 00:43:33)*

虽然异步 I/O 和 `epoll` 非常精妙，但平心而论，直接手写这套 API 对程序员的心智负担太重了。所有优秀系统设计的出发点都是为了让人用得更爽——既然程序员脑子里觉得最舒服的依然是顺序的、阻塞式的线程代码（想睡一秒就写 `sleep(1)`，想读数据就写 `read(fd, buf, size)`），那么**如果允许我们自己设计一门编程语言和编译器，完全可以把这份脏活累活丢给编译器去 Hack**：

```c
// 程序员写下的舒适代码（看似阻塞）
sleep(1);                 // wait_until(T >= cur + 1s);
read(fd, buf, size);      // wait_until(fd has data);
```

编译器在后台自动将其改写为异步非阻塞形态：

```c
// 编译器自动转换后的底层实现
put_myself_into_sleep(1); yield();
while (read_async(fd, buf, size) == -EAGAIN) {
    yield();
}
```

![编译器将同步阻塞 I/O 自动改写为异步 yield 循环](images/shot_00_44_50.avif)

把这一步推向极致，我们就发明了 **Goroutine**！它的运行机制（即经典的多对多 M:N 调度模型）可以这样构建：

1. 在每个 CPU 核心上启动一个真正由操作系统调度的工作线程（Go Worker Thread，相当于协程调度器），这些工作线程在一个死循环里不断从队列中捞取可运行的 Goroutine 来执行。
2. 当某个 Goroutine 调用标准库里的 `sleep` 或网络/文件 I/O（注意必须是语言标准库接管的 API，如果你自己用汇编强行发起阻塞系统调用，还是会把底层工作线程卡死）而暂时无法继续时，运行时系统会将其标记为阻塞、移出可执行队列并 `yield`，转而把等待的 fd 交给后台的 `epoll` 统一监听；一旦超时到期或数据到达，调度器再把这个 Goroutine 重新放回就绪队列，分配到空闲的 Worker Thread 上继续跑。

```mermaid
graph TD
    subgraph UserSpace ["Go 运行时 (用户空间调度)"]
        G1["Goroutine 1"]
        G2["Goroutine 2"]
        G3["Goroutine 3 (I/O 阻塞中)"]
        G4["Goroutine N"]
        Q["可运行 Goroutine 队列"]
        EP["epoll / 定时器监听"]
        G1 --> Q
        G2 --> Q
        G4 --> Q
        G3 -- "EAGAIN / 移出队列" --> EP
        EP -- "fd 就绪 / 重新入队" --> Q
    end
    subgraph KernelSpace ["操作系统内核 (多核并行)"]
        W1["OS Worker Thread 1 (CPU 0)"]
        W2["OS Worker Thread 2 (CPU 1)"]
    end
    Q --> W1
    Q --> W2
```

于是，Goroutine 既保留了用户态协程的极度轻量，又能借助多个底层 OS 线程**真正跑在多核 CPU 上实现硬件级并行**，同时对程序员暴露的接口依然如同普通线程般直观。

### 3.4 Go 语言的同步与通信：Channels 与 Mandelbrot-Go

*(参考时间: 00:48:45)*

除了 Goroutine 本身，Go 语言在同步机制上也做了一个令人拍案叫绝的设计。尽管所有 Goroutine 都跑在同一个进程里、彼此共享内存，但 *Effective Go* 却提出了这样一句传世名言：

> “Do not communicate by sharing memory; instead, share memory by communicating.”（不要通过共享内存来通信；相反，要通过通信来共享内存。）—— *Effective Go*

![Effective Go 并发哲学与 UNIX 管道的类比](images/shot_00_48_50.avif)

仔细想想前面学过的互斥锁和信号量：它们只解决了**同步**问题，并没有解决**通信**问题——数据传递依然得靠程序员手工维护共享缓冲区，并在访问前后小心地加锁解锁，稍有疏忽就会出错。

然而早在半个世纪前的 UNIX 时代，就已经存在一种把同步与通信完美合一的机制了，那就是**管道（Pipe）**：

```bash
(cat *.txt; cat *.cpp) | wc -l
```

这行熟悉的 Shell 命令本质上就是一个天然的并发计算图：`cat` 源源不断产生一行行数据，`wc -l` 读一行处理一行，多个进程并行协作，自带生产者/消费者同步。Go 语言把 UNIX 的管道搬进了共享内存的多线程时代，化身为 **Channel**——任何 Goroutine 之间都可以像进程创建管道那样随手创建 Channel，既完成了数据传递，又顺手搞定了同步。

Go 能如此纯粹地继承 **UNIX Philosophy** 一点也不奇怪，因为它的设计者正是 **Rob Pike**、**Ken Thompson** 和 **Russ Cox** 这些 UNIX 体系的元老与核心人物。

在 [Mandelbrot-Go 演示](https://jyywiki.cn/OS/demos/concurrency/mandelbrot-go) 中，只需写一个 `go worker(...)` 就能轻松启动并发节点（`go` 关键字就是轻量级的 `spawn`），多个 Goroutine 按行分块并行计算 Mandelbrot 集并通过 `done` Channel 汇报进度，另一个 `monitor` Goroutine 则用 `select` 同时监听 `done` 信号与定时器 `tick` 实现实时预览，最后通过 `finish` Channel 通知主线程写文件退出。

![Mandelbrot-Go 代码结构与 Channel 通信](images/shot_00_52_20.avif)

不过在终端现场演示时也有个小插曲：启动 4 个 Goroutine 时它在多核上欢快地并行计算；而当把并发数拉到 4000 个时，程序却因同步 Bug 出了点小问题——顺带印证了“AI 帮我写的代码也是会有 Bug 的”。

![终端运行 Mandelbrot-Go 多 Goroutine 并发演示](images/shot_00_53_30.avif)

---

## 四、方案二：描述计算图——前端世界、Promise 与异步编程

*(参考时间: 00:54:18)*

说完 UNIX 到 Go 这一脉“轻量化线程”的演化史，现在让我们把时钟拨回 **1995 年**，去看看另一条完全平行的世界线。

### 4.1 另一条平行的世界线：10 天诞生的 JavaScript

1995 年，**Brendan Eich** 加入网景（Netscape），被委以重任：设计一种能直接嵌入网页中运行的脚本语言，用来吸引习惯了 Java（当时已开始兴起）的开发者。他只花了 **10 天** 时间，东拼西凑揉合了 C、Java、Scheme 和 Self 的特性，造出了 **JavaScript**。人类命运的齿轮，就此开始转动。

![JavaScript 的诞生与《犀牛书》vs《蝴蝶书》对比梗图](images/shot_00_55_25.avif)

由于 Brendan Eich 本人的核心兴趣其实是**函数式编程**，他对设计这门网页脚本语言起初并不算特别上心，于是留下了无数堪称“灾难级”的语法坑（正如图中厚厚的《JavaScript 权威指南（犀牛书）》与薄薄的《JavaScript 语言精粹（蝴蝶书）》形成的鲜明反差）：

- **动态绑定的 `this`**：JavaScript 里的 `this` 与 C++、Python、Java 完全不同，它是在函数被调用时动态绑定的。早期用过 React 的开发者一定对必须四处手写 `.bind(this)` 否则就会冒出莫名其妙的 `undefined` 记忆犹新。
- **弱类型转换的“三位一体”**：就像神学里的三位一体梗（Father = God, Son = God, Holy Spirit = God，但彼此互不相等），按照 ECMAScript 标准，在浏览器的 F12 控制台里，你会看到 `0 == []`、`0 == "0"`、`0 == "\t"` 全都成立，但 `[]`、`"0"`、`"\t"` 两两之间却并不相等！这种弱类型机制写起来一时爽，一不小心就会埋下极难排查的隐患。

![JavaScript 类型转换“三位一体”梗图与控制台复现](images/shot_00_56_00.avif)

但历史总爱开玩笑——也正因为 Brendan Eich 偏爱函数式编程，他机缘巧合地把 **Function as First-Class Citizen（函数作为一等公民）** 塞进了 JavaScript，为日后整个异步编程与现代前端生态的爆发埋下了最关键的火种。

### 4.2 互联网时代的序幕：从 Web 1.0 到 Web 2.0

*(参考时间: 00:56:45)*

把目光投向那个刚刚从 PC 走向互联网的 1990 年代：Amazon（1994）、Yahoo（1994）、eBay（1995）、Google（1998）相继诞生，中国互联网初代“三巨头”新浪、搜狐、网易也都在同一时期起步。

那时的 **HTTP 协议** 比大家想象的简单得多（推荐阅读 MDN 的 [*Evolution of HTTP*](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Evolution_of_HTTP)）：客户端只要发一段纯文本请求（例如 `GET /mypage.html`），服务端（如 `nginx`）就把对应的 HTML 文本原样吐回来。我们可以直接在终端用 `curl -i https://jyywiki.cn/OS/2026/` 验证，返回的不过是 `HTTP/1.1 200 OK` 加上几行响应头和 HTML 正文。

![早期 Web 1.0 页面风格（Yahoo 与复古页面复刻）](images/shot_00_57_25.avif)

![终端使用 curl -i 查看 HTTP 文本响应](images/shot_00_58_10.avif)

在 Web 1.0 的早期，网页甚至是**没有 CSS** 的：

- 页面的视觉排版全靠 `<font>` 标签和 `<table>` 表格，硬生生把页面划成二维网格。
- 要想做出一个带漂亮圆角边框的矩形框，没有现成的 CSS 属性可用，必须先请设计师在 Photoshop 里画好整张效果图，再由专门的“切图工程师”精细测算每一个像素的坐标，把圆角和边框切成一张张小图片，严丝合缝地拼进表格单元格里，最后在中间格子填上文字。
- 更重要的是，早期的网页是**完全静态**的：想看新内容，只能点击超链接，让浏览器从零开始重新加载一整个新页面（当年由 AI 复刻的 199X 年复古页面里那些满屏乱飘的浮动广告窗，前几年甚至还能在一些高校教务系统上见到）。

转折发生在 **1999 年**左右，一个划时代的 API 诞生了——`XMLHttpRequest`，由此催生了 **AJAX（Asynchronous JavaScript and XML）**。你没看错，当时传输的数据格式还不是今天大家习以为常的 JSON，而是 XML，原因在于彼时的 Java 后端应用广泛使用 XML。

![从 Web 1.0 到 Web 2.0：XMLHttpRequest 与 AJAX](images/shot_01_01_00.avif)

`XMLHttpRequest` 允许 JavaScript 代码在后台随时向服务器请求数据；再结合 JavaScript 原本就能任意增删改查网页 DOM 元素的能力，**网页第一次实现了“后台局部刷新”**，彻底迈入了 MVC 分离的 Web 2.0 时代：只要能向后端查询状态、又能动态修改图形界面，传统桌面应用程序能做的任何事，网页几乎都能做了！

到了 **2006 年**，**jQuery** 带着标志性的 `$` 横空出世：

```javascript
$(document).ready(function(){ /* code */ });
$("#myElement").text("新内容").css("color", "red");
```

`$` 本质上就是一套简洁的 **DOM Query Language**（在现代浏览器中已经内化为 `document.querySelector`）：整个网页界面是一棵 DOM 树，开发者可以用类似查询字符串的语法瞬间选中树上的节点，修改样式、替换文本或注入新元素。正如我们在 [Web 和事件编程演示](https://jyywiki.cn/OS/demos/concurrency/web) 中看到的那样：把 `modernize.js` 脚本直接粘贴进那个充满 `setInterval` 动画和复古表格的 `shopper.html` 控制台回车——瞬间“天就亮了”，内容分毫未改，界面立刻蜕变成带有圆角输入框与按压动效的现代网页。

![执行 modernize.js 瞬间将复古网页改造为现代风格](images/shot_01_03_38.avif)

这种用 HTML + CSS + JavaScript 构建图形界面的便捷程度，很快把传统 GUI 框架（GTK、Qt、MFC——用 Qt 写过高级程序设计大作业的同学一定深有体会）甩在了身后。Google 甚至把 Word、Excel、PowerPoint 搬进了浏览器（Google Docs），还推出了整个底层跑着 Linux、表面只暴露一个 Chrome 浏览器的 **ChromeOS**。虽然 ChromeOS 和 Chromebook 没能在全球市场取得预期成功（后来微软也放弃自家 IE 内核，直接基于 Chromium 做出了 Edge 浏览器），但要论谁真正继承了 ChromeOS “用 Web 技术栈承载一切轻应用”的遗志，某种意义上正是今天的**微信小程序**。

![Google Docs 与浏览器承载一切应用的演进](images/shot_01_04_10.avif)

### 4.3 JavaScript 并发编程：Run-to-Completion 与回调地狱

*(参考时间: 01:05:22)*

网页既然要像桌面应用一样响应用户鼠标点击、定时器动画以及随时发起的网络请求，就天生离不开**并发**——因为你永远不知道用户何时点击按钮，也不知道后端响应何时才能返回。

但问题来了：JavaScript 是一门定位为“零门槛、打开 HTML 写一行就能跑、不需要任何编译工具链”的脚本语言。如果让毫无并发理论基础的网页开发者去直接写操作系统线程、处理 Data Race（数据竞争）和 Atomicity Violation（原子性违反），分分钟就会把网页写崩。

为此，JavaScript 选择了一套既能表达并发、又极其安全简单的模型——**基于事件的并发模型（Event-based Concurrency）**：

1. **禁止任何计算节点并行**：所有的事件处理器（Event Handler，如页面加载、鼠标点击、网络响应到达）被排入一个队列，由单线程依次取出执行。
2. **Run-to-Completion（运行至完成）**：每一个事件处理器一旦开始运行，绝不会被中途抢占或 `yield` 切走，必须一口气执行到函数返回（因此每一个事件天然就是**原子的**，彻底消灭了 Data Race 和 Atomicity Violation；但副作用也很明显——如果你在事件处理器里不小心写了个死循环或耗时过长的计算，整个网页就会彻底卡死、失去响应）。
3. **没有任何 Blocking I/O**：JavaScript 里不存在会阻塞线程的 `read()` 系统调用。像 `$.ajax(...)` 这样的网络请求或定时器调用都会**立即返回**，由浏览器底层去异步等待；等到数据真正返回时，再往事件队列里插入一个新的后续事件。

```mermaid
sequenceDiagram
    participant Q as 事件队列 (Event Queue)
    participant JS as JS 单线程执行器
    participant Net as 浏览器底层网络/定时器

    Q->>JS: 取出事件 1 (如页面加载 / 点击)
    Note over JS: Run-to-Completion (不可打断)
    JS->>Net: 发起异步请求 $.ajax (立即返回)
    JS-->>Q: 事件 1 执行完毕
    Q->>JS: 取出事件 2 (如另一处点击)
    JS-->>Q: 事件 2 执行完毕
    Net-->>Q: 网络数据返回，插入新事件 (Callback)
    Q->>JS: 取出回调函数并执行
```

![JavaScript 基于事件的单线程并发模型](images/shot_01_07_30.avif)

然而，这套看似安全的“回调（Callback）”机制很快暴露出灾难性的工程可读性问题——**回调地狱（Callback Hell）**。假如业务逻辑需要按顺序完成三件有依赖关系的事：先请求用户信息 -> 拿到 `user.id` 后再去拉取好友列表 -> 再去拉取第一个好友的动态，代码往往就得写成这样：

```javascript
$.ajax({
    url: '/api/user',
    success: function(user) {
        $.ajax({
            url: `/api/user/${user.id}/friends`,
            success: function(friends) {
                $.ajax({url: `/api/friend/${friends[0].id}`, ...});
            },
            error: function(err) { ... }
        });
    }, ...
});
```

![回调地狱（Callback Hell）嵌套代码展示](images/shot_01_10_15.avif)

原本一条再清晰不过的 `A -> B -> C` 顺序逻辑，被硬生生拆成了三个嵌套的函数，每多一步依赖就多增加两级缩进，代码迅速腐化为无法维护、难以调试的“屎山”。真的很难想象地球上的程序员们竟能忍受着这样反直觉的 API 写法，硬生生撑起了 Web 2.0 时代的半壁江山。

### 4.4 回归“描述计算图”：Promise 与 `async`/`await` 语法糖

*(参考时间: 01:12:12)*

为了把程序员从回调地狱中解救出来，JavaScript 社区诞生了无数库，最终沉淀为我们今天的“版本答案”——**Promise**（严格来说对应并发理论里的 Promise/Future 概念）。

Promise 的本质，就是**直接在代码里显式构建“未来将会完成”的计算图节点**：

- 调用 `fetch(...)` 时，它不会阻塞等待，而是立即返回一个状态为 `pending`（等待中）的 `Promise` 对象——相当于向你立下一份“承诺/契约”。等网络响应回来后，它的状态就会转变为 `fulfilled`（已完成）或 `rejected`（失败）。
- 通过 `.then()` 可以串联计算图的先后边，通过 `.catch()` 捕获沿途异常；而 `Promise.all([...])` 则相当于多线程里的 `join()`——它会把多个并发 Promise 汇聚成一个新节点（注意 `Promise.all()` 本身同样立即返回一个新的 Promise）：

```javascript
useEffect(() => {
    fetch(`/api/localhost/?action=demo&path=${path}`)
        .then(response => response.json())
        .then(fetchedData => setData(fetchedData))
}, []);

Promise.all([
    fetch(...).then(...), fetch(...).then(...), ...
]).then(
    // succeeded
).catch(
    // error handling (catches exceptions in the fetch)
)
```

![Promise 与 Promise.all 构建计算图依赖关系](images/shot_01_12_40.avif)

```mermaid
graph LR
    subgraph CallbackHell ["Callback Hell (代码结构断裂)"]
        A1["$.ajax(A)"] --> B1["success: function() { $.ajax(B) ... }"]
        B1 --> C1["success: function() { $.ajax(C) ... }"]
    end
    subgraph PromiseGraph ["Promise 计算图模型"]
        P1["fetch(1) -> Promise"] --> J["Promise.all() [join]"]
        P2["fetch(2) -> Promise"] --> J
        J --> T[".then() 汇聚处理"]
        T --> E[".catch() 统一异常处理"]
    end
```

尽管 `.then()` 链式调用已经比回调嵌套清爽了很多，但它依然没有彻底解决顺序逻辑、分支选择、循环结构在书写上的割裂感——程序员心里最自然的想法还是像写同步代码那样一行接一行。既然编程语言和编译器掌握在我们自己手里，还能不能再简单一点？当然可以：**`async` / `await` 语法糖**！

```javascript
async function fetchData(token) {
  const response = await fetch(
    `/api/submissions/?token={token}`
  )
  return response.json()
}
await Promise.all([fetchData('1234'), fetchData('5678')])
```

在课程 Online Judge 网页检查提交令牌（Token）的实战演示中，我们在浏览器控制台运行这段代码就能清楚看到背后的等价变换（编译器/转译器负责帮我们生成真正丑陋的链式回调代码，把痛苦留给编译器，把优雅留给程序员）：

- `async function f()` 会被自动包装成返回一个 Promise 的普通函数：`function f() { return new Promise(...) }`；
- `await f()`（甚至 `await 1`、`await "hello"` 也会被包装成已完成的 Promise）则等价于把当前语句之后的所有后续逻辑递归地塞进 `Promise.resolve(f()).then(...)` 里：在等待 `Promise.all([fetchData('1234'), fetchData('5678')])` 时，执行会稍微停顿片刻，等两个并发节点全部返回（控制台输出各自的 `not a valid token` 结果）后再继续往下走。

![在浏览器控制台演示 async/await 与 Promise 状态](images/shot_01_16_35.avif)

### 4.5 从前端到全栈：ES6 与操作系统之上的新应用生态

*(参考时间: 01:19:36)*

从 1995 年仓促拼凑出来的 10 天玩具语言出发，JavaScript 一度陷入各种第三方库“军阀混战”的局面；直到 **ECMAScript 2015（ES6）** 统一标准（甚至还能用 JavaScript 自己写的 Transpiler 把新标准语法编译成老版本 JS 以兼容旧浏览器），这门语言及其运行环境（浏览器 + Node.js）之上，竟然生长出了一整套堪比操作系统的庞大应用生态：

- **现代前端与全栈框架**：Angular、React、Vue、Bootstrap、Tailwind CSS，以及后端/全栈的 Express、Next.js、NestJS；
- **跨界桌面与终端应用**：用 Web 技术打包桌面应用的 **Electron**（造就了如今几乎人手一个的 **VS Code**）；甚至还有人觉得既然能用 React 写网页，为什么不能用 React 写命令行界面呢？于是诞生了 [**Ink**](https://github.com/vadimdemedes/ink)——如今大名鼎鼎的 AI 编程工具 **Claude Code** 的终端交互界面，底层正是用 Ink 实现的；此外还有移动端的 React Native；
- **打破性能边界的尝试**：更疯狂的开发者把 C/C++ 代码编译成浏览器里运行的 `asm.js` 和之后的 [**WebAssembly**](https://webassembly.org/docs/faq/)，让 JavaScript 与原生系统代码互通互调；
- **丰富的数据与图形工具**：比如用于绘图的 Mermaid、浏览器端机器学习的 TensorFlow.js，以及被 AI 玩得炉火纯青的 3D 图形库 Three.js。

![从前端到全栈：ES6 与现代 JavaScript 应用生态](images/shot_01_20_50.avif)

回顾整节课，其实我们沿着两条看似无关的技术脉络走了一遍：**线程为什么有代价、并发 Bug 为何难缠，以及人类是如何通过“线程轻量化（协程 / Goroutine）”与“语言级计算图抽象（Event Loop / Promise / `async`/`await`）”这两条路线来驯服并发的**。从 `malloc` 的 Slab 分级分配到异步编程模型，背后的核心思想始终高度一致：深刻理解真实世界的 Workload，再用恰当的抽象来降低系统代价；而当单台机器的资源终究不够用时，这套计算图与事件驱动的思想进一步延伸到分布式系统，便催生了今天的 Serverless 架构。

---

## 附：官方参考与延伸阅读

- **第一章 · `malloc`/`free` 与内存分配研究**
  - 1995 年经典内存分配综述论文：[Dynamic Storage Allocation: A Survey and Critical Review (Paul R. Wilson et al., 1995)](http://jyywiki.cn/OS/manuals/malloc-survey.pdf)
- **第二章 · 线程的代价**
  - 课程官方实验演示：[线程的代价 — thread-cost (jyywiki.cn)](https://jyywiki.cn/OS/demos/concurrency/thread-cost)
- **第三章 · 协程与 Goroutine**
  - 用户态轻量级线程演示：[轻量级线程的实现 — coroutine (jyywiki.cn)](https://jyywiki.cn/OS/demos/concurrency/coroutine)
  - Go 语言并发实战演示：[Mandelbrot-Go (jyywiki.cn)](https://jyywiki.cn/OS/demos/concurrency/mandelbrot-go)
- **第四章 · 前端世界、Promise 与异步编程**
  - HTTP 协议演进历史：[MDN: Evolution of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Evolution_of_HTTP)
  - Web 与事件驱动改造演示：[Web 和事件编程 — web (jyywiki.cn)](https://jyywiki.cn/OS/demos/concurrency/web)
  - React 命令行渲染框架：[Ink — React for interactive command-line apps (GitHub)](https://github.com/vadimdemedes/ink)
  - 浏览器原生字节码标准：[WebAssembly FAQ](https://webassembly.org/docs/faq/)

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
