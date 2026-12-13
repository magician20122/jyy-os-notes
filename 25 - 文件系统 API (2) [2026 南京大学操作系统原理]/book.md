# 25 - 文件系统 API (2)

- **课程**：南京大学《操作系统原理》2026 春季学期
- **讲师**：蒋炎岩 (jyy)
- **课程主页**：[https://jyywiki.cn/OS/2026/](https://jyywiki.cn/OS/2026/)
- **官方讲义**：[https://jyywiki.cn/OS/2026/lect25.md](https://jyywiki.cn/OS/2026/lect25.md)
- **原视频**：[https://www.bilibili.com/video/BV12gVs6SExQ/](https://www.bilibili.com/video/BV12gVs6SExQ/)
- **版权声明**：CC BY-NC 4.0，署名归南京大学蒋炎岩

## 目录

1. [一、回顾与问题：把文件系统视为数据结构](#_2)
2. [二、监控：从 `inotify` 到 eBPF 与即时系统](#inotify-ebpf)
3. [三、快照：持久化数据结构与 Git / Btrfs](#git-btrfs)
4. [四、覆盖：OverlayFS 与容器分层](#overlayfs)
5. [五、终极的虚拟化：用户态文件系统（FUSE）](#fuse)
6. [六、小结：摆脱块设备思维，释放系统机制的想象力](#_3)
7. [附：官方参考与延伸阅读](#_4)

## 一、回顾与问题：把文件系统视为数据结构

*(参考时间: 00:00:00)*

上一讲我们讨论了文件系统中“增删改查（CRUD）”这一部分的 API。大家在日常使用电脑时早已十分熟练：在 Windows 资源管理器中右键新建目录、编辑文本文件，对应的就是操作系统中 `mkdir`、`rmdir`、`getdents` 等基础操作；更进一步，我们还看到了 `link` 与 `symlink`（硬链接与符号链接）机制——既可以给同一个文件建立两份指向完全相同内容的目录项，改一处另一处同步生效，也可以创建类似快捷方式的符号链接。此外，文件还带有丰富的元数据：从 UNIX 默认的 `mode`（读、写、执行权限），到 Windows FAT 文件系统中的各类属性，再到支持把任意键值对（key-value）直接附着在文件上携带流转的扩展属性（Extended Attributes, `xattr`）与 ACL。

不过，这些都还只是面向单个文件或目录的“简单一小步操作”。当然，我们完全可以写一个应用程序去管理成千上万个这样的文件；但操作系统所能做的事情远不止于此。上一讲中已经出现过一个颇具启发性的**文件系统级 API**——`mount`（挂载）。它允许我们将一个块设备（抽象为字节序列），甚至文件系统里的某个普通文件（通过回环设备），把其上的整个文件系统直接挂载到当前目录树中，凭空“长出”一整棵子树。

今天，我们回到一个最根本的视角：**文件系统本质上是一个数据结构——一个抽象数据类型（Abstract Data Type, ADT）。**

既然文件系统是数据结构，理论上我们就可以在这个数据结构上定义各种远超普通增删改查的高级操作。回顾一下算法与数据结构课上见过的两类经典技巧：

1. **持久化数据结构（Persistent Data Structure）**：只要底层支持“随机读 + 仅追加写（Random Read + Append-only Write）”，就能把历史上的每一个版本完整保存下来，支持随时回溯到过去任意时间点的快照。
2. **集合与区间的全局操作（Lazy Tag 思想）**：假设你要维护一个整数集合 $\{3, 5, 10\}$，现在需要支持“对集合中所有元素同时加 $10$”。朴素的做法是遍历全部元素修改为 $\{13, 15, 20\}$；但另一种更巧妙的做法是只在数据结构旁边悄悄记下一个“全局 $+10$”的标记（Lazy Flag）：查询 $5$ 时加上标记返回 $15$；若要向集合插入新元素 $9$，只需实际存入 $-1$，取出时加上 $+10$ 恰好得到 $9$。在数组中对整个区间加值而不破坏优秀的时间复杂度，依靠的也是这类精巧的语义设计。

数据结构里既然能玩出这么多花样，凭什么文件系统不能？基于这一思路，本讲围绕文件系统的四大高级机制展开：

- **监控（Monitoring）**：无需暴力遍历，在文件变化时主动通知应用；
- **快照（Snapshot）**：用持久化数据结构的思想管理历史状态（Git 与 Btrfs）；
- **覆盖（Overlay）**：把多个目录“拼凑”成虚拟视图（OverlayFS 与 Docker 分层）；
- **终极虚拟化（FUSE）**：既然文件系统就是数据结构，干脆直接在用户态用代码实现任意行为。

---

## 二、监控：从 `inotify` 到 eBPF 与即时系统

### 2.1 “监控”的需求与暴力轮询的困境

*(参考时间: 00:04:06)*

先来看一个非常实际的需求：**当文件系统发生变化时通知我，最好能明确告诉我究竟是哪个文件变了。**

做过 Web 开发（无论是前端还是后端）的同学对此一定不陌生。以调试模式（Debug Mode）启动后端服务器（例如 Flask 或大家实验中的 `httpd`）时，假定 `a.py` 中把 `/hello` 路由到了某个处理函数，程序运行后代码就已经加载进进程地址空间。如果你此时修改了 `a.py`，如果不重启，进程内存里运行的仍然是旧逻辑；因此框架需要监控文件变动并自动触发热重载（Reload）——创建新进程、杀掉旧进程。在现代前端框架如 Next.js 中，热重载做得更加极致：你在编辑器里修改一个 CSS 样式并按下保存的瞬间，旁边的浏览器页面就会立刻刷新；如果让 Coding Agent 在旁修改前端样式，你甚至能亲眼看着页面随着 Agent 的每一次保存一点一点实时演化出想要的界面。

其实，哪怕操作系统不提供任何专门的监控 API，仅凭已有的 CRUD 操作原则上也能实现这一功能。比如下面这行利用 `bash` 进程替换（Process Substitution）和 `stat` 编写的 Shell 脚本：

```bash
diff <(stat -c '%n %y' **) <(sleep 2; date > a.txt; stat -c '%n %y' **)
```

![使用 stat 与 diff 实现文件变更轮询的命令演示](images/shot_00_06_03.avif)

这段命令的含义非常直观：

- `<(...)` 会把括号内任意命令的标准输出虚拟成一个“文件”，喂给需要两个文件参数的 `diff` 命令；
- `stat -c '%n %y' **` 会输出当前目录及各级子目录下所有文件（需在 `bash` 中启用 `globstar` 特性支持 `**`）的文件名（`%n`）和最后修改时间（`%y`）；
- 中间休眠 2 秒并往 `a.txt` 写入新内容，再执行一次 `stat` 并作 `diff`。如果期间没有任何文件改动，`diff` 返回空；一旦有修改，`diff` 就会精确指出发生变化的条目。

既然如此，为什么还需要操作系统提供专门的机制？试想，如果目录中存在**几百万个文件**，每次轮询都要发起几百万次文件元数据查询。尽管现代操作系统会把热点文件和目录项缓存在内核内存中（Page Cache / Dentry Cache），日常小规模项目的轮询性能还不至于太难看；可一旦数据量膨胀到百万级，或者面对的是像上节课演示的光盘（转起来有秒级延迟）、U 盘这类慢速存储设备，暴力遍历就变得完全不可接受。在数据结构的设计理念中，支持 $O(d)$ 复杂度的修改与通知（Notify）才是正道。

### 2.2 `inotify` 与 Python `watchdog`

*(参考时间: 00:08:51)*

现代操作系统充分考虑了这类需求。在 Linux 中，查看 `man 7 inotify` 就能看到内核专门提供的文件系统事件监控机制。这里讲师演示了直接让 Coding Agent 阅读手册并提取核心用法，其核心 API 极其简洁：

```c
int inotify_init(void);  // 返回一个文件描述符 fd
int inotify_add_watch(int fd, const char *pathname, uint32_t mask);
int inotify_rm_watch(int fd, int wd);
```

![使用编程助手查询并解析 inotify(7) 手册页面](images/shot_00_09_30.avif)

需要注意 Linux 设计中的一个一贯哲学：**一切（尽可能）皆文件描述符。** `inotify_init()` 返回的也是一个 `fd`。这意味着你可以像监听网络套接字或管道一样，用 `epoll` 或 `select` 同时监听多个 `inotify` 实例；一旦关心的数据结构事件发生，内核就会向该 `fd` 写入事件结构体。不过要注意，`inotify_add_watch` **默认是不递归的（non-recursive）**，监听整棵目录树需要手动为子目录逐一注册 watch。

`inotify` 在日常系统中无处不在：

- **文件管理器自动刷新**：即使有人通过 SSH 连上你的机器，在终端里对桌面路径执行 `touch`，图形界面的文件管理器也能立刻刷新显示；
- **编辑器自动重载**：VS Code 等编辑器借助它感知磁盘上的外部文件修改；
- **`systemd` 与 `tail -f`**：`systemd` 监控单元文件（unit files）变动，`tail -f` 阻塞等待文件新内容写入。

在 Python 生态中，[`watchdog`](https://github.com/gorakhargosh/watchdog) 库对底层的 `inotify`（Linux）、`FSEvents`（macOS）等平台接口做了良好的跨平台封装，同时也提供基于轮询的退化实现（`PollingObserver`）：

```python
observer = Observer()  # 若只有 CRUD API，则退化为 PollingObserver()
observer.schedule(event_handler, ".", recursive=True)
observer.start()
```

课堂上用 `tmux` 分屏演示了 Vibe Coding 写出的 `watchdog` 监听脚本：左侧运行监听程序，右侧在当前目录新建子目录并执行 `touch a.txt`。

![tmux 分屏演示 Python watchdog 监听文件创建与目录修改事件](images/shot_00_11_51.avif)

观察左侧输出的事件流，会发现一个常被忽略的底层细节：当你执行 `touch a.txt` 时，触发的事件不止 `created a.txt`，同时还会触发**当前目录自身的 `modified` 事件**——因为目录本质上也是一个存储目录项列表的文件，新增文件改变了目录内容。此时一个自然的问题是：如果在多层嵌套目录 `t/1/2/` 下创建 `a.txt`，父目录的修改时间会一路向上冒泡传导到 `t/1` 和 `t` 吗？实测证明**不会**——只有直接父目录 `t/1/2` 的修改时间（mtime）和事件被更新，更上层的目录保持不变。同学们课后也可以让 AI 分别用 `strace` 对比 `Observer()` 与 `PollingObserver()` 的系统调用序列，直观感受事件驱动与轮询的本质差异。

### 2.3 从 `strace`/`inotify` 到可编程探针：eBPF

*(参考时间: 00:13:36)*

写完 `watchdog`，我们不妨把格局再放大一些。还记得前几节课展示过的酷炫小工具吗？在终端里实时显示当前系统中所有进程对块设备发起的读、写以及粉红色的落盘同步（`sync`）操作柱状图——其背后的脚本就是 `bio-trace.bt`（基于 `bpftrace`）。

![终端实时可视化进程块设备读、写与同步（sync）I/O 操作](images/shot_00_13_55.avif)

仔细想想，`inotify` 监控的是目录和文件的变化；可实际上，我们真正想监控的往往不只是文件，而是**整个操作系统在运行过程中各种内部状态的变化**。因为回到本课程贯穿始终的核心世界观——**Everything is a state machine（一切皆状态机）**。

回想大家亲手写过的 NEMU 模拟器：操作系统不过是一段直接运行在硬件（或 NEMU）上的 C 代码，执行过程中无非就是函数调用、结构体字段读写。从这个角度来看：

- `strace` 提取程序发起了哪些系统调用；
- `ltrace` 提取程序调用了哪些动态库函数；
- `inotify` 本质上相当于一个全局的、专门针对 `open` / `close` / `modify` 等文件系统系统调用的 `strace`。

它们的本质一模一样：**从操作系统内核的执行状态中提取信息。**

既然以前我们能用 `LD_PRELOAD` 劫持（Hook）用户态的 `malloc`、`free`、`printf` 甚至时间函数做出“变速齿轮”，那么我们为什么不能自己写一段代码，直接插入到操作系统内核的各个关键位置（Hook Points / Probes）？每当内核调用某个函数或到达某个检查点时，自动执行这段代码，拿到函数标识与参数，把信息写入队列传回用户态——果真如此，你甚至理论上不需要内核专门为你写死一个 `inotify` 系统调用了！

**恭喜你，你刚刚重新发明了如今极其火热的 eBPF（Extended Berkeley Packet Filter）！**

#### 为什么名字里带着“Packet Filter”？

eBPF 的名字暴露了它的起源——网络子系统。网络设备是计算机系统中速度最快的 I/O 设备之一。讲师提到一个对比：块设备还可以用 `read`/`write` 甚至 `mmap` 访问，但这些方式面对现代网卡通通失灵。数据中心一台服务器的网卡带宽动辄几百 Gbps，在上面看包计数器（packet count）时，甚至会觉得 64 位整数都在飞速逼近溢出；海量网络包产生的中断需要几十个 CPU 核心共同响应才接得住。（顺带一提，如今的高速存储设备也越发“活成了网卡的样子”，Linux 于是推出了基于环形缓冲区 Ring Buffer 设计的异步 I/O 接口 `io_uring`。）

在如此高的吞吐下，假定你要在防火墙里丢弃来自某段 IP 地址的所有数据包。如果把每个包都拷贝到用户空间，由用户态程序判断后再通知内核丢弃，**上下文切换（Context Switch）的开销将彻底拖垮性能**。最自然的解决方案就是：把一小段过滤逻辑直接注入内核，内核每收到一个包就在原地跑一下这段代码，当场决定放行还是丢弃。将这一思想从网络包过滤推广到内核任意函数入口、跟踪点（Tracepoint），就诞生了今天的 eBPF。

#### eBPF 虚拟机架构与安全机制

eBPF 本质上是一个嵌入在内核中的轻量级“只读”虚拟机（概念上就像大家写的 NEMU 迷你指令集），其核心设计如下：

```mermaid
graph TD
    A["用户态编写 eBPF C 代码"] --> B["编译为 eBPF 字节码"]
    B --> C["通过 bpf() 系统调用注入内核"]
    C --> D{"内核 Verifier 静态校验"}
    D -- "存在无界循环 / 越界访问" --> E["拒绝加载"]
    D -- "通过: 确保 Bounded Execution" --> F["JIT 编译器优化为本地机器指令"]
    F --> G["挂载到 Tracepoint / Kprobe 等 Hook Point"]
    G --> H["内核事件触发探针: r1 指向 Context"]
    H --> I["BPF_CALL 调用受控 Helper 与 BPF Map"]
    I --> J["写入 Ring Buffer / Map 供用户态读取"]
```

- **RISC-like 指令集与寄存器**：共有 `r0`–`r10` 共 11 个寄存器。在探针（Probe）入口执行时，`r0` 用于返回值，`r1` 指向包含上下文信息（如参数、状态）的 `context` 结构体。虽然概念上是虚拟机，但最终会经过内核 JIT 编译器直接翻译成当前 CPU 体系结构的本地机器指令以保证极高性能。
- **受控的副作用（`BPF_CALL <helper>`）**：eBPF 程序不能随便读写内核内存或直接调用任意内核函数，只能通过专用指令 `BPF_CALL` 调用内核暴露的有限辅助函数（Helper），例如 `bpf_get_current_pid_tgid()` 获取当前进程/线程 ID，或者 `bpf_map_lookup_elem()` 操作内核预实现的 **BPF Map**。由于安全限制，你无法在 eBPF 里手写链表或红黑树，必须借助 BPF Map 来统计和存储数据。
- **严格的验证器（Verifier）**：内核在加载字节码时执行严苛的静态检查，只允许**有界执行（Bounded Execution）**——如果存在无界循环或潜在的非法内存解引用，Verifier 会直接拒绝加载。
- **Verifier 与编译器的真实 Bug**：再严格的基础设施也难免有虫子。讲师分享了自己和学生在生产环境中踩到的真实案例（详见文末学生博客）：他们在 eBPF 程序里写了一个 `printf` 调试输出，仅仅在它前面加了一段循环，结果那个按照程序语义**百分之百应该被执行**的 `printf` 竟然凭空消失了——被优化编译器误判为死代码给“优化掉（optimized out）”了！

![bio-trace.bt 中基于 tracepoint 的 eBPF 监控程序代码](images/shot_00_21_25.avif)

回过头再看 `bio-trace.bt`，它挂在内核暴露的 `tracepoint:block:block_rq_insert` 等跟踪点上，把事件打印到缓冲区再送回用户态展示。你可以让 AI 列出 Linux 内核暴露的全部 `tracepoint`，然后充分发挥想象力——比如讲师提到的一个“天马行空”的案例：Vibe Code 一个 eBPF 程序捕获所有键盘按键和鼠标移动，再结合 `execve` 系统调用追踪以及 Vim 编辑器 Buffer 随时间演化的快照，全部喂给大语言模型，让模型逐帧点评你的操作：“刚才那步编辑你本可以按更少的键完成”。虽然这是个极度“自虐”、心智负担极高的学习辅助工具，但在 eBPF 的加持下，实现它几乎毫不费力。

### 2.4 反思：当“规范即一切”（Specification is all you need）

*(参考时间: 00:25:38)*

讲完 `inotify` 和 eBPF，讲师现场做了一个极具启发性的演示：打开 AI 助手（课上使用了一个轻量 Flash 模型，讲义中亦演示了 `deepseek-v4-pro (high)`，一次对话成本仅 ¥0.72），**假装自己对 `inotify` 和 eBPF 一无所知**，只给出前面那个极其低效但行为语义完全正确的 Shell 原型：

> “我想要等价于 `diff <(stat -c '%n %y' **) <(sleep 2; date > a.txt; stat -c '%n %y' **)` 的功能。在允许使用任意 Linux 机制的前提下，有没有高效的实现方法？”

![AI 模型针对文件监控需求给出的机制演进建议](images/shot_00_27_16.avif)

模型迅速列出了方案演进：先指出轮询（Polling）的局限，紧接着给出 `inotify` 和可监控整个挂载文件系统的 `fanotify`；只要再多追问一句或让它深入思考（think hard），它也能顺理成章地祭出 eBPF 这类“大杀器”。

这呼应了讲师此前展示过的招聘要求：**关键不在于你背下了多少库和 API，而在于你具备在陌生领域解决问题的能力。** 过去，一名 Web 后端工程师需要记忆大量框架、系统调用和底层库；而在今天这个大模型时代，**机制与策略彻底分离**，出现了前所未有的机遇：

> **Specification is all you need!（你只需要清晰定义规范！）**

你依然需要保持对计算机系统底层原语的高度敏感（knowledgeable），知道哪些能力是系统能做到的、哪些原语可以组合。在此基础上，你只需要能用最简单甚至性能奇烂无比的代码，写出一个**功能正确（Correct）的原型或规范**，然后对 AI 说：“这就是我想要的语义，请帮我借用操作系统底层机制写出高效实现。”当然，你仍需掌握软件工程方法、测试与质量保障手段，防止 AI 出现幻觉，并在它出幻觉时能把系统拉回正轨——一旦具备这种能力，你的工程生产力就会瞬间暴涨。

讲师还分享了前一天刚读到的 Ion Stoica 等人发布的新论文：[*The time is here for just-in-time systems: challenges and opportunities*](https://arxiv.org/abs/2605.24096)。论文提出：有了基于 LLM 的 Coding Agent，我们可以走向 **Just-in-Time Systems（即时系统）**——不再预先分发一套通用却臃肿的软件，而是根据目标机器的操作系统环境、具体工作负载（Workload）和系统性质，**从零实时合成并持续特化整个系统**。沿着这个思路再推进一步：如果未来有一天你对当前操作系统提供的 API 不满意，或许只需向系统诉说应用层需求，AI 就能在运行时（on-the-fly）直接修改并重编译操作系统内核来高效满足你——在百万上下文大模型的时代，由 Agent 自己提议测试、自己验证并把内核改对，已经不再是天方夜谭。

---

## 三、快照：持久化数据结构与 Git / Btrfs

*(参考时间: 00:31:23)*

监控之外，文件系统另一个极其重要的需求是**快照（Snapshot）**。

回到开篇的公式：**随机读（Random Read） + 仅追加写（Append-only Write） = 持久化数据结构（Persistent Data Structure）**。假设我们有一棵二叉树处于版本 `V0`，现在要往其中插入一个新节点，如何既得到新版本 `V1`，又不破坏 `V0`？非常简单：所有未发生修改的子树维持原指针不动，仅将**从根节点到新插入节点这条路径上的所有节点**重新拷贝一份并连好指针，标记为 `V1` 即可。

![持久化二叉树通过路径拷贝同时保留 V0 与 V1 历史版本](images/shot_00_31_50.avif)

这样一来，`V0` 和 `V1` 两个版本（乃至历史上所有的版本）就全部以极低的空间代价同时保留了下来。而在我们日常使用的工具中，就有一位从本学期第一节课起大家就在用、却往往知其然不知其所以然的典型代表——**Git**。

### 3.1 Git 的本质与三大对象（`.git/objects/`）

*(参考时间: 00:32:23)*

讲师顺带吐槽了今年研究生复试时令他“雷倒”的一幕：面试每位同学时他都会问“什么是 Git”，结果有摇头说不知道的，有回答“从网上下载代码的工具”的，甚至没有一个同学能清晰说出 `git rebase` 究竟在做什么，更很少有人点出“快照”与“持久化数据结构”。因此，今天有必要彻底把 Git 的黑盒拆开。

在课堂终端演示中，讲师现场初始化了一个全新的 Git 仓库，删掉 `.git/hooks/` 下的示例脚本，确认一切都只是普通目录和文件——如果删掉 `.git`，所有版本历史也就随之消失。接着创建 `a.txt`（内容为 `hello`）并提交，再将其修改为 `hello world` 做第二次提交。此时查看 `.git/objects/`，会发现里面多出了不少以两位十六进制字符命名的子目录及文件。直接 `cat` 它们只能看到乱码，因为 Git 的对象是**经过 zlib 压缩存储的**。

于是讲师直接让 AI 现写了一个小工具 `git-cat`（把路径作为参数解压并打印内容），然后用一条命令遍历当前仓库的所有对象：

```bash
ls .git/objects/*/* | xargs ./git-cat
```

![使用自制 git-cat 工具查看 .git/objects/ 下的 blob、tree 与 commit 对象](images/shot_00_36_56.avif)

输出一目了然！Git 的持久化对象池（像极了上一讲介绍的 Nix Store）中只包含以下三类核心对象：

1. **`blob`（文件数据块）**：格式为 `blob [length]\0[content]`。刚刚的 `hello` 和修改后的 `hello world` 作为两个独立的 `blob` 同时安安静静地躺在 `.git/objects/` 里。
2. **`tree`（目录树快照）**：格式为 `[mode] [filename]\0[hash]...`。记录了类似 `100644 a.txt` 这样的文件权限（是否可执行等 `mode` 信息）以及文件名到对应 `blob` 或子 `tree` 哈希值的映射（其中哈希为二进制存储）。
3. **`commit`（提交节点）**：纯文本格式，包含 `tree [hash]`、`parent [hash]...`、作者信息、时间戳以及提交说明（如 `add a.txt`、`modify a.txt`）。

```mermaid
graph LR
    HEAD[".git/HEAD (ref: refs/heads/main)"] --> Main["refs/heads/main (Commit Hash)"]
    Main --> C2["Commit 2 (modify a.txt)"]
    C2 -- "parent" --> C1["Commit 1 (add a.txt)"]
    C2 -- "tree" --> T2["Tree 2"]
    C1 -- "tree" --> T1["Tree 1"]
    T2 -- "100644 a.txt" --> B2["Blob 2 (hello world)"]
    T1 -- "100644 a.txt" --> B1["Blob 1 (hello)"]
    Stash["refs/stash (Stash Commit)"] -- "parent 1" --> C2
    Stash -- "parent 2" --> S0["Next Stash Commit"]
```

这种设计极其干净：**所有历史对象只增不减（Append-only），只要不执行 `git gc` 清理垃圾，哪怕你误删了分支或者制造了没有任何引用的“孤儿 commit”，它的 `tree` 和 `blob` 依然全部留在文件系统里**。除了 `git reset --hard` 会直接抹掉尚未提交的本地工作区改动外，其余历史状态都能通过 `git reflog` 完整捞回来！

### 3.2 分支、`HEAD` 与 `Stash`：全是指针游戏

*(参考时间: 00:38:50)*

理解了三大对象，Git 里剩下的概念几乎全都是**用纯文本文件保存的指针**：

- **分支（`refs/heads/[branch]`）**：打开 `.git/refs/heads/master`（或 `main`），里面就是一个 40 位的十六进制 commit 哈希值。执行 `git checkout -b new` 时，`.git/objects/` 纹丝不动，只是在 `refs/heads/` 下多了一个名为 `new` 的文本文件，抄入相同的哈希值；当你在这个分支上执行 `git commit` 时，Git 生成新的 `blob`/`tree`/`commit` 对象，再把 `refs/heads/new` 文件里的哈希值向后挪一步。
- **`HEAD` 是“指针的指针”**：打开 `.git/HEAD`，内容通常是 `ref: refs/heads/main`，指向当前所在的分支指针（也可以直接写入某个 commit hash，即所谓 Detached HEAD 状态）。为了证明这里毫无魔法，讲师直接在 `.git/` 下“依葫芦画瓢”手动新建了一个名为 `TAIL` 的文本文件并写入早期某次提交的哈希值，紧接着执行 `git diff HEAD TAIL`——Git 立刻乖乖输出了两次提交之间的差异！
- **`Stash`（工作区暂存栈）**：当你开发到一半不想提交到分支、需要临时暂存修改时，可以执行 `git stash push`。用 `git-cat` 查看 `.git/refs/stash` 指向的对象，会发现它本质上也是一个普通的 `commit`（提交信息类似于 `WIP on ...`），唯一特别之处在于它有**两个 `parent`**：一个指向当时的 `HEAD`，另一个指向下一条 stash 记录（`next stash`）。多个 `stash` 就这样用两个父指针串成了一个链式栈，自然支持 `push` 和 `pop`。

借助 AI 读取 `.git/**/*`，你甚至可以直接让它把任意项目的对象池和引用关系渲染成 Mermaid 图或 SVG 结构图，彻底看清仓库里发生的一切。顺便一提，这位用极简文件系统对象和纯文本指针就解决分布式版本管理的作者，正是 Linux 之父 Linus Torvalds——从早年难用到令人崩溃的 SVN（Centralized `checkin`/`checkout`）时代走过来，Git 的出现彻底重塑了整个软件工程生态（针对大文件场景，后来也只需在其上叠加 Git LFS 等轻量扩展即可）。

### 3.3 处理分叉的提交：Merge、Cherry-pick 与 Rebase

*(参考时间: 00:45:04)*

既然分支可以自由创建，多人或跨设备协作时历史就不再是线性的。假设从共同祖先（Common Ancestor, `CA`）出发，本地开发了提交 `A -> B`，而远端推进到了 `C -> D`（这也正是大家平时拉取课程实验代码框架并同步更新时最常遇到的场景）。处理分叉主要有三种核心策略：

![共同祖先（Common Ancestor）分叉后的 Merge 与 Rebase 演化示意图](images/shot_00_46_35.avif)

1. **Fast-forward（快进）**：如果本地根本没有独有的 `A` 和 `B`，那么远端 `C -> D` 严格位于本地之后，Git 无需创建任何新对象，只需把本地分支指针直接向前滑到 `D` 即可。
2. **Merge（三方合并）**：当双方各自走远时，执行 `git merge` 会创建一个新的合并提交 `E`，它同时拥有 `B` 和 `D` 两个 `parent`（课堂上演示了用 `--no-ff` 强制生成合并提交，从 `git-cat` 输出中可以清楚看到两个 `parent` 字段）。计算内容时，无论 `CA` 到 `B` 或 `D` 中间经历了一百万个提交，Git 都会把中间过程展平，只对比**共同祖先 `CA`、本地终点 `B` 和远端终点 `D`** 三棵树做三方合并。
3. **Cherry-pick 与 Rebase（变基）**：假设你在十年前 fork 了一份 Linux 内核，十年间上下游早已面目全非，全量 `merge` 绝无可能；此时上游修复了一个与你的改动互不冲突的安全补丁，你只想把那单个提交拉过来，就可以使用 `git cherry-pick`。把某次提交看作“前后两棵树的差异（diff 补丁）”，`cherry-pick` 就是把这份 diff 重新应用（`apply`）到当前位置。

而 **`git rebase` 的底层原理，正是连续的 `cherry-pick`**：

```bash
# 假设本地从 CA 分叉出了 A -> B，远端推进到了 D
git reset --hard D
git cherry-pick A   # 等价于提取 diff(CA, A) 并 apply，生成新节点 A'
git cherry-pick B   # 等价于提取 diff(A, B)  并 apply，生成新节点 B'
```

```mermaid
graph TD
    subgraph Merge 策略
        M_CA["CA"] --> M_A["A"] --> M_B["B"]
        M_CA --> M_C["C"] --> M_D["D"]
        M_B --> M_E["E (Merge Commit)"]
        M_D --> M_E
    end
    subgraph Rebase 策略
        R_CA["CA"] --> R_C["C"] --> R_D["D"]
        R_D -. "cherry-pick diff(CA, A)" .-> R_A["A'"]
        R_A -. "cherry-pick diff(A, B)" .-> R_B["B'"]
    end
```

Rebase 制造了一种“虽然我们是并行开发的，但仿佛别人先做完了 `C -> D`，我再在 `D` 之后接着写 `A' -> B'`”的整洁线性假象，从而省去了一个 Merge Commit。但讲师郑重提醒：**变基是一个非常危险的操作！**

- 在无冲突（如修改不同文件）时，设为默认拉取策略很清爽；但只要 `cherry-pick` 序列中的某一步出现冲突，后面每一步接连 `apply` 都可能连环冲突，解决起来极度痛苦，此时基本应该果断放弃并退回 `merge`。
- 更隐蔽的风险在于：即便自动 Rebase 一路绿灯通过，它也可能在代码里埋下**逻辑冲突的定时炸弹**。因此 Rebase 完成后，务必逐个检查 `A'`、`B'` 以及整体 diff，确认语义没有被自动合并篡改。讲到这里，你对 Git 的掌握其实已经超过了 90% 的日常使用者。

### 3.4 历史总在重演：从单线程 Git 到 `git worktree`

*(参考时间: 00:52:15)*

讲师在备课时惊奇地发现了一个跨越数十年的历史隐喻：

还记得早期的 UNIX 吗？它最初只有单进程模型，每个进程内部一条执行流，彼此隔离；直到 `pthread` 把单进程拆成共享地址空间的多线程，才一举打开了“魔鬼的盒子”，逼着我们花好几节课去和并发 Bug 斗智斗勇。**Git 其实也是一样——它最初是严格为“单线程开发者”设计的**：一个工作区（Working Directory）、一个 `HEAD` 指针、一套线性的 commit 与 stash 操作。

一旦你被迫在同一个仓库上开启“多线程并发”工作流，痛苦就来了：你正在一个分支上改代码改到一半（没法提交），老板忽然来电让你立刻切到另一个分支修高危漏洞——你只好 `git stash`，切换分支开工；修到一半老板又打来第二个电话插队更高优先级 Bug，你只好再次 `git stash`……陷入绝望的 **`git stash` 地狱**。好在出于起码的人道主义，人类老板一般不会同时催你干三件以上的事，两个 stash 勉强还能应付。

但在 **Agentic AI 时代（Agent Swarm 与 Test-time Scaling）**，情况彻底变了：你往往需要在同一台机器、同一个代码仓库上同时派出十几个 Coding Agent 并行干活！虽然可以把整个仓库物理拷贝好多份，但从 2015 年（Git 2.5）起，Git 本身就已经提供了一个更优雅的官方答案——**`git worktree`**。

既然底层是持久化数据结构（历史对象不可变），**复制一棵树的逻辑视图根本没有任何存储代价**——只需要另建一个目录，把指针指回同一个对象库即可！讲师现场演示了 `git worktree add ../hotfix`：进入 `../hotfix` 查看其中的 `.git`，会发现它**不再是一个目录**，而是一个纯文本指针文件：

```bash
git worktree add ../hotfix
cat ../hotfix/.git
# 输出类似: gitdir: .../.git/worktrees/hotfix
```

![使用 git worktree add 创建工作树并查看其 .git 指针文件](images/shot_00_56_40.avif)

顺着这个路径查看 `.git/worktrees/hotfix`，里面根本没有 `objects/` 目录，只有一套独立的 `HEAD`、索引等轻量级指针！在今天的 Agent Swarm 工作流中，`git worktree` 已成为绝对刚需：让每个 Sub-agent 在各自独立干净的 worktree 分支上并行探索和提交，最后由主 Agent 统一合并验证——SICP 里学过的函数式编程与不可变数据结构的含金量，直到今天还在不断上升！

### 3.5 文件系统级的持久化快照：Btrfs

*(参考时间: 00:58:22)*

顺着 Git 的思路再往前走一步：既然持久化数据结构这么好用，为什么不干脆直接用持久化数据结构来实现整个文件系统呢？

“你能想到的事情，世界上一定已经有人实现过了。”这就是 **Btrfs（B-tree File System）**。它把块设备上的所有数据、目录树和卷全部组织成以写时复制（Copy-on-Write, CoW）和仅追加方式维护的多叉 B-tree（例如扇出极大的 4096 叉树，从而把索引树深度压得非常浅）。

![Btrfs 基于写时复制（CoW）B-tree 的快照机制示意图](images/shot_00_59_10.avif)

Git 依托下层文件系统把对象丢进 `.git/objects/`，而 Btrfs 则是从裸块设备开始亲手搭起持久化数据结构。因此，在 Btrfs 上创建整棵文件系统的快照几乎没有任何开销，只需一个 `ioctl` 系统调用即可瞬间给当前根指针起个名字冻结下来：

```c
ioctl(fd, BTRFS_IOC_SNAP_CREATE, ...);
```

讲师回忆，大约十几年前刚尝试在生产环境用 Btrfs 时还踩过不少会导致文件系统崩溃的 Bug，如今已逐步走向稳定；不过由于本课程聚焦于应用视角的操作系统而非内核底层实现，这里只点明其与 Git 同源的设计哲学，不再深入展开。

---

## 四、覆盖：OverlayFS 与容器分层

*(参考时间: 01:00:51)*

如果说监控和快照勉强还能用传统的 CRUD 思想去模拟（比如轮询和全量拷贝），那么接下来这个机制则彻底颠覆了我们对目录的认知——**一个目录，可以是“拼凑”出来的。**

### 4.1 联合挂载（Union Mount）与两个“杀手级应用”

这一思想最早可以追溯到 UnionFS 的研究论文。设想磁盘上有两个普通目录：`upper/` 和 `lower/`（各自可以包含多级子目录和文件，例如 `upper/` 下有 `a.txt`，`lower/` 下有 `a.txt` 和 `b.txt`）。借助 Linux 的 `mount` 系统调用，我们可以把它们上下叠放在一起，合成一个虚拟的 `merged/` 目录：

![将 upper/ 与 lower/ 目录叠加挂载为虚拟 merged/ 目录的原理图](images/shot_01_02_20.avif)

这个虚拟目录的语义极其简洁：

- **读优先看 `upper/`**：当访问 `merged/` 中的文件时，内核先去 `upper/` 查找；若存在直接返回（重名文件会覆盖掉下层的同名文件），若不存在再去 `lower/` 查找；
- **写全部落入 `upper/`**：对 `merged/` 的任何修改都只会写入 `upper/`，`lower/` 始终保持只读不变。

哪怕只支持一层 `lower/` 配一层 `upper/`，就足以支撑两个极具威力的 Killer Applications：

1. **光盘批量打包刻录**：假设你需要用刻盘命令 `burn /path-to-dir/ /dev/cdrw0` 把一套 600 MB 的软件同时刻录到 16 台光驱中，唯一的不同是每张盘里需要放一个 1 MB 大小、包含独立激活码的 `verify-key.exe`。若没有联合挂载，为了并行刻录你不得不把 600 MB 的文件拷贝 16 份；而有了 `upper/` + `lower/`，只需共享一份 600 MB 的只读 `lower/`，搭配 16 个各自仅 1 MB 的 `upper_1/` ~ `upper_16/` 挂载出 16 个虚拟目录并行刻录，几乎不占额外空间。
2. **高风险系统“试升级”（`overlayroot`）**：讲师调侃自己早年用 Ubuntu 时，如果隔了太久没升级直接执行一次 `sudo apt dist-upgrade`，电脑大概率会“成砖”（后来换回 Debian 后系统稳定了很多）。把整个根文件系统 `/` 设为只读的 `lower`，在另一块磁盘上建一个空的 `upper` 挂载到 `/`，然后再放心大胆地执行系统升级：无论 `apt` 修改了 `/usr/share`、`/etc` 配置还是 `systemd` 触发器，旧系统都在 `lower` 中安然无恙。如果重启成砖，只需进入 `initramfs` 卸掉 `upper` 即可瞬间起死回生；如果试运行一切正常，直接用 `rsync` 将变更同步回 `lower`，就完成了系统更新的“提交（Commit）”。

### 4.2 Linux `OverlayFS` 机制剖析与实时演示

*(参考时间: 01:08:12)*

Linux 内核原生提供了这一机制，即 **OverlayFS**，而且支持将多个只读 `lower` 层叠加在一起：

```bash
mount -t overlay overlay \
    -o lowerdir=L1:L2:...,upperdir=U,workdir=W \
    path_to_merged
```

其中有几个关键机制与约束需要注意：

- `workdir` 必须是一个位于同文件系统上的空目录，供内核内部实现原子操作使用（非空会报错）；
- 只能有一个可写的 `upperdir`，但可以串联多个只读的 `lowerdir`。

讲师在右侧分屏实时监控目录树结构，通过 `demo.sh` 现场展示了几种典型操作下的行为：

![OverlayFS 实时监控演示：文件写入、Copy-up 与删除产生的 whiteout 对象](images/shot_01_09_40.avif)

1. **新建与修改新文件**：往 `upper/` 写入或直接在 `merged/` 修改 `a.txt`，`upper/` 与 `merged/` 同步变化。
2. **修改 `lower/` 中的旧文件（Copy-up）**：在 `merged/` 中改写原本只存在于 `lower/` 的 `lower.txt` 时，`lower/lower.txt` 纹丝不动，内核会自动将其内容提升拷贝（Copy-up）到 `upper/lower.txt` 后再写入修改。
3. **删除 `lower/` 中的旧文件（Whiteout）**：既然 `lower/` 绝对不允许改动，那在 `merged/` 里执行 `rm lower.txt` 后，系统怎样才能让用户再也看不见它呢？就像哈希表删除元素需要留下一个“墓碑（Tombstone）”一样，OverlayFS 会在 `upper/` 中创建一个**特殊的字符设备文件**（主次设备号为 `0, 0`），称为 **whiteout 文件**。如果你直接去 `cat upper/lower.txt` 会收到 `Permission denied`，但在 `merged/` 视角下，这个文件已经被彻底“抹去”了。

讲师笑道，有了这种机制，过去困扰无数人的“网吧管理”难题迎刃而解——用户上机哪怕拥有极高权限把系统折腾得面目全非，下机后删掉他的 `upper` 就能一键还原。而在南京大学举办大规模程序设计竞赛或上机考试时，也正是用这套方案管理考场机器：将考试机的 `/home` 做成 Overlay，真实的 `upper` 放在考生无权触及的后台路径；上午场考生在 `upper_am` 里答题，中午只需重新挂载一个空的 `upper_pm` 即可迎接下午场考生——前后两场互不可见，赛后又能完整保留并回收每一场次的原始答题目录。

### 4.3 Docker 的多层镜像原理

*(参考时间: 01:12:07)*

当然，只拿 OverlayFS 去管网吧未免大材小用——它真正改变世界的舞台，是容器技术（如 Docker）。课堂上以讲师自己的 Online Judge 镜像 `Dockerfile` 为例展示了这一过程：

```dockerfile
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
...
RUN apt-get update
RUN apt-get install -y ... && apt-get upgrade -y
```

![Dockerfile 中每条 RUN 指令依次将 upper 固化为下层只读 layer 的叠加过程](images/shot_01_12_40.avif)

从文件系统的视角看，构建镜像时的每一条 `RUN` 指令都在依次堆叠持久化层（Layer）：

```mermaid
graph TD
    L0["基础镜像层: ubuntu:22.04 (只读 lower)"] --> L1["Layer 1: RUN apt-get update (曾作为 upper，完成后封存为 lower)"]
    L1 --> L2["Layer 2: RUN apt-get install ... (封存为 lower)"]
    L2 --> C1["容器实例 1 的可写 upper 1"]
    L2 --> C2["容器实例 2 的可写 upper 2"]
```

- 启动第一条 `RUN` 时，基础镜像 `ubuntu:22.04` 作为 `lower`，内核挂载一个临时 `upper` 供容器执行 `apt-get update`；指令结束后，这个 `upper` 被固化为新的只读 Layer，直接叠加到下一条 `RUN` 的 `lower` 栈顶；
- 如此一层一层向上累积（又一次体现了 Append-only 的持久化结构）；
- 这也解释了一个工程实践中的常见现象：如果你中途发现漏装了一个软件包，修改前面某条 `RUN` 或基础镜像会导致**该层之上的所有缓存失效**，必须从修改点重新执行（replay）后续全部构建步骤；正确的快速增量做法是在 `Dockerfile` 末尾**新增一条 `RUN`**，让前面所有层继续作为只读 `lower` 命中缓存；
- 最终运行容器时，Docker 只需把镜像的所有只读 Layer 串成 `lowerdir`，再为每个容器实例单独分配一个轻量可写的 `upperdir`——于是你可以用极低的成本同时拉起无数个彼此隔离、却共享同一份只读底座的“虚拟机”（容器）。Docker 内部并没有什么神秘魔法，核心正是 OverlayFS。

---

## 五、终极的虚拟化：用户态文件系统（FUSE）

*(参考时间: 01:15:54)*

回顾前面走过的路：即便没有 `inotify` 或 Git，我们也能通过轮询和整目录拷贝的普通 CRUD 来勉强实现；到了 OverlayFS，我们已经开始改写文件系统的语义——把多个目录合并为单一视图。

此时不妨再追问最后一个终极问题：**既然文件系统本身就是个数据结构，而我们早就学过数据结构了，凭什么不能自己直接写一个 `fs.c` 来定义任意的文件系统行为？**

其实内核自己就是这么干的。比如 Linux 中的 `/proc` 文件系统，它的 `getdents64` 等系统调用完全由内核代码自定义实现——因此在 `/proc` 里存在着许多你用 `ls` 根本看不到、但只要知道名字就能直接 `cd` 进去的“真正隐藏目录”（如 `/proc/<pid>` 的部分子项或特定任务入口）。只要能编写文件系统实现，这种行为全由你说了算。

### 5.1 `FUSE` 架构与 `struct fuse_operations`

过去想要自定义文件系统，必须编写并加载高危的内核模块；而现在我们有更通用、更安全的办法——**FUSE（Filesystem in User Space，用户态文件系统）**。

```mermaid
graph LR
    App["用户态应用 (ls / cat / echo)"] -- "系统调用 (open / read / readdir / write)" --> VFS["Linux 内核 VFS 层"]
    VFS -- "转发请求至 /dev/fuse" --> Driver["用户态 FUSE 驱动 (如 ggfs)"]
    Driver -- "执行自定义逻辑并返回数据" --> VFS
```

内核中的 FUSE 模块只需充当桥梁，把 `lookup`、`open`、`read`、`write`、`readdir` 乃至 `setxattr`（扩展属性）等全部标准 UNIX 文件系统操作转发给运行在用户态的 FUSE 驱动程序。开发者唯一要做的，就是填充 [`struct fuse_operations`](https://libfuse.github.io/doxygen/structfuse__operations.html) 结构体里的回调函数指针：

```c
int (*setxattr)(const char *, const char *, const char *, size_t, int);
```

从此，文件系统彻底摆脱了“块设备上增删改查”的束缚：**你的代码是图灵完备的（Turing-complete），只要你想得到，就一定能做到。** 背后甚至可以没有任何真实磁盘文件，每次读取返回随机数、写入触发远程 API 调用，全由你的 `fs.c` 决定。

### 5.2 现场演示：`ggfs`（Galgame File System）

*(参考时间: 01:18:13)*

还记得上一讲中用一大堆符号链接（Symlink）拼出来的文字冒险游戏吗？今天讲师带来了它的终极升级版——**GGFS（Galgame File System）**。

这次不再需要在磁盘上生成成百上千个符号链接文件，而是直接基于 `libfuse`（`FUSE_USE_VERSION 26`）实现了自定义的 `struct fuse_operations`（包含 `readdir`、`open`、`read`、`write` 等）。

![挂载 ggfs 到 /tmp/ggfs 并通过文件读写推进 Galgame 状态机](images/shot_01_19_33.avif)

在终端里 `make` 编译并运行挂载后，执行 `mount` 可以看到 `galgamefs` 已经挂载到了 `/tmp/ggfs`：

- 进入 `/tmp/ggfs`，目录里立刻出现了剧情文件和选项文件，但它们**在磁盘上没有对应任何真实的数据块**，全部由内存中的 C 程序实时虚拟生成；
- 执行 `cat` 读取状态文件，内核回调 `read()` 函数返回当前剧情文本；
- 往指定文件写入选择（如 `echo ... > ...`），内核触发 `write()` 回调，驱使 `ggfs` 内部的游戏状态机发生跃迁——紧接着再次查看目录，里面的文件名和内容已随之彻底改变！

### 5.3 FUSE Hacks：万物皆文件系统的奇思妙想

*(参考时间: 01:20:23)*

借助 FUSE，人类开发者已经把“Everything is a file”的哲学玩出了各种令人拍案叫绝的用法：

- **把任何远端资源映射为本地目录**：
  - `sshfs`：将远程 SSH 服务器目录直接代理挂载到本地，所有本地工具透明读写；
  - `aitfs`：将远程 Git 仓库挂载成本地目录；
  - **`dbfs`（Database File System）**：像 FAT 这样古老的文件系统在断电崩溃时极易损坏不一致；而 SQLite 等数据库借助 WAL 日志能够严格保证事务原子性与崩溃一致性。通过 FUSE 用 SQLite 作为底层存储引擎（把每次文件系统操作改写为 SQL 查询），就能直接构建出具备强一致性的“安全文件系统”。
- **把非文件系统的数据结构改造成文件系统接口**：
  - **[`ffs`](https://mgree.github.io/ffs/)（File File System）**：能把 JSON 等结构化数据直接挂载成一棵目录树——JSON 的 Key 变成子目录，Value 变成目录里的 `value.txt`；往 `value.txt` 写入新值，底层序列化后的 JSON 即刻同步更新。一瞬间，整个 UNIX 世界积淀了几十年的命令行工具（`ls`、`grep`、`sed`、`awk`、`find`）全都可以直接拿来操作 JSON！
- **实现非常规的定制化语义**：
  - **真正隐藏的 `.学习资料114514`**：只要在 `readdir` / `getdents64` 中故意跳过这个名字不返回，但允许 `lookup` / `open` 正常解析它——那么无论别人怎么 `ls -la` 都绝对看不到它，唯有知道暗号的人才能精准 `cd` 进去；
  - 以及刚才现场跑起来的 **`ggfs`**——用标准 POSIX 文件读写驱动一整套互动状态机，“Everything is a file 的终极实现”。

---

## 六、小结：摆脱块设备思维，释放系统机制的想象力

*(参考时间: 01:22:25)*

从上一讲的 [Symlink Game](https://jyywiki.cn/OS/demos/persistence/ggmaker)（仅凭符号链接就在目录树里构建出任意图结构与状态机），到今天我们把“文件系统是一个抽象数据结构”这句话展开出的整套高级机制——

- 高效提取内核状态变化的 **监控**（`inotify` 与 eBPF）；
- 依托不可变对象与写时复制的 **快照**（Git 与 Btrfs）；
- 拼合多层级目录实现沙箱与分发的 **覆盖**（OverlayFS 与 Docker）；
- 彻底打破磁盘 CRUD 边界的 **用户态虚拟化**（FUSE）。

只要摆脱“文件系统 = 块设备上的普通文件增删改查”这一固有印象，将其视为可以任意编程的抽象数据结构，操作系统提供给我们的系统调用与内核机制，就足以赋予开发者无限的创作空间。

---

## 附：官方参考与延伸阅读

- **第二章 · 监控与即时系统**
  - Python `watchdog` 课程演示：[watchdog Demo (jyywiki.cn)](https://jyywiki.cn/OS/demos/persistence/watchdog)
  - Python `watchdog` 官方仓库：[gorakhargosh/watchdog (GitHub)](https://github.com/gorakhargosh/watchdog)
  - Linux Block I/O eBPF 追踪演示：[打开 Linux Block I/O (jyywiki.cn)](https://jyywiki.cn/OS/demos/persistence/bio)
  - eBPF 验证器与编译器语义缺陷案例：[eBPF Promises (blog.igns.top)](https://blog.igns.top/posts/ebpf-promises/)
  - 即时系统（Just-in-Time Systems）前沿论文：[The time is here for just-in-time systems: challenges and opportunities (arXiv:2605.24096)](https://arxiv.org/abs/2605.24096)
- **第四章 · 覆盖**
  - OverlayFS 课程演示：[OverlayFS Demo (jyywiki.cn)](https://jyywiki.cn/OS/demos/persistence/overlay)
- **第五章 · 终极的虚拟化（FUSE）**
  - libfuse 核心接口文档：[`struct fuse_operations` (libfuse Doxygen)](https://libfuse.github.io/doxygen/structfuse__operations.html)
  - 将 JSON 等数据挂载为目录树的项目：[ffs: File File System](https://mgree.github.io/ffs/)
  - 符号链接状态机延伸实验：[Symlink Game (jyywiki.cn)](https://jyywiki.cn/OS/demos/persistence/ggmaker)

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
