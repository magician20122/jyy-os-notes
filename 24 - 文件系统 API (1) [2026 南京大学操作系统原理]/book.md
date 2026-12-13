# 24 - 文件系统 API (1)

- **课程**：南京大学《操作系统原理》（2026 春季学期）
- **讲师**：蒋炎岩（jyy）
- **课程主页**：https://jyywiki.cn/OS/2026/
- **官方讲义**：https://jyywiki.cn/OS/2026/lect24.md
- **原视频**：https://www.bilibili.com/video/BV1hAGr6vEi9/
- **版权声明**：本课程讲义与内容遵循 [Creative Commons BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 许可，署名归南京大学蒋炎岩。

## 目录

1. [回顾与引子：从块设备到文件系统](#1)
2. [目录树的挂载：让多个存储设备融入同一个世界](#2)
3. [目录树 API：增删改查与链接机制](#3-api)
4. [文件的元数据与扩展属性](#4)
5. [附：官方参考与延伸阅读](#_2)

---

## 1. 回顾与引子：从块设备到文件系统

*(参考时间: 00:00:00)*

### 1.1 存储设备的底层抽象与直访困境

在上一讲中我们看到，尽管底层的存储介质在物理实现上极其复杂——无论是 SSD 还是 HDD，其内部甚至都藏着一台完整的计算机系统（例如显微镜下可见的控制器芯片，就连微小的 TF/SD 卡内部都嵌有一颗 ARM 处理器和 FTL 闪存转换层），但硬件向操作系统暴露的 I/O 接口却非常简单：**块设备（Block Device）**。

块设备向外界提供的核心接口本质上只有两个操作：
- `read_block(id)`：读取指定编号的数据块；
- `write_block(id, data)`：向指定编号的数据块写入数据。

当然，如果考虑数据落盘与持久化一致性，设备还会提供一个用于查询数据是否真正写入磁盘（而非滞留在设备缓存或 SSD 的 DRAM 中）的刷盘同步接口。但由于磁盘按“块”而非按“字节”访问，硬件和总线协议通常会把较多的比特打包成一个较大的访问单元（例如 512 字节或 4 KB），从而节省控制器空间与电路开销。剩下的磨损均衡、坏块管理等复杂性，全部由设备内部的芯片默默消化，操作系统无需操心。

块设备通过总线接入计算机后，操作系统借助设备驱动程序即可调用 `read_block` 和 `write_block`。在课堂终端上运行 `lsblk` 命令，可以看到系统当前识别到的块设备。例如，在一张 TF 卡上，我们可以看到类似 `/dev/mmcblk0` 的设备，以及它下面的 `/dev/mmcblk0p1`、`/dev/mmcblk0p2` 等分区。

![使用 lsblk 查看系统中的块设备与分区](images/shot_00_01_30.avif)

其中，`/dev/mmcblk0` 代表整张存储卡原始的字节序列，而设备开头的一小段元数据（分区表）记录了各个分区的起始位置与大小，将一块物理设备逻辑切分成了多个独立的块设备（如 `mmcblk0p1`、`mmcblk0p2`）。

既然 `/dev/mmcblk0p1` 已经是一个文件，而且我们知道在操作系统里可以通过 `open("/dev/mmcblk0p1", O_RDWR)` 配合 `lseek` 或 `mmap` 将它映射到进程的地址空间中，直接像访问内存一样读写它，那为什么不让普通进程直接访问设备文件呢？

答案显而易见：**如果让所有进程直接共享并操作同一个块设备，整个系统就会彻底乱套。** 大家在实现 `malloc()` 和 `free()` 实验时已经深有体会：在多个并发执行流之间安全地共享和修改同一份底层数据结构是一件极度麻烦的事情，极易产生写入冲突与数据损坏。因此，操作系统必须在块设备之上再构建一层抽象，把存储设备井然有序地管理起来——这层抽象就是**文件系统（File System）**。

本讲我们将聚焦于**人类使用的文件系统 API**（源自 UNIX 早期为程序员和日常用户设计的经典接口）；而在下一讲中，我们则会进一步探讨现代程序与 AI Agent 所使用的文件系统 API。

---

### 1.2 地址空间与磁盘的对称抽象：从虚拟内存到文件

*(参考时间: 00:03:10)*

今天我们从**数据结构（Abstract Data Type）**的视角来剖析文件系统。其实，在持久化（Persistence）之前，计算机系统已经在内存抽象上走过一轮几乎完全相同的演进路径：

1. **物理内存（DRAM）**：硬件上的一根根内存条（比如两条 8 GB 内存条插在主板上组成 16 GB 物理内存），其底层模型本质上是一个从 `0` 到 `16G` 的字节数组 `char[]`。甚至从总线传输特性来看，内存也经常采用 Burst（突发）方式一次连续传输多个字节，与块设备颇有几分神似，只是 CPU 通过存储层次结构（Memory Hierarchy）和缓存间接访问它。
2. **虚拟内存与地址空间**：借助 CPU 内部的 MMU（相当于给每个进程戴上了一副“VR 眼镜”），操作系统为每个进程虚拟出了一个平坦、独立（也可按需共享页面）的虚拟地址空间，支持通过 `mmap` 灵活映射。
3. **堆内存管理**：在平坦的虚拟地址空间之上，C 标准库构建了 `malloc()` 和 `free()`。
4. **高级数据结构**：在 `malloc()` 和 `free()` 之上，才诞生了链表、集合（set）、映射（map / dictionary）等各种高级数据结构——比如 Python 中的 `list`、`set`、`dict`，归根结底都建立在这条抽象链条之上。

既然我们能在 RAM 上通过 `char[]` 层层构建出任意抽象数据类型（ADT），就没有理由不能在磁盘上如法炮制——两者无非是按“字（word）”随机访问与按“块（block）”访问的区别而已。

```mermaid
graph TD
    subgraph 内存抽象路径
        M1["物理内存 DRAM (char[])"] --> M2["虚拟内存与 mmap (平坦地址空间)"]
        M2 --> M3["堆分配器 (malloc / free)"]
        M3 --> M4["内存数据结构 (list, set, map)"]
    end

    subgraph 存储抽象路径
        D1["物理磁盘 Block Device (read_block / write_block)"] --> D2["虚拟磁盘 File (可变长 vector<char>)"]
        D2 --> D3["文件操作 API (read, write, lseek, ftruncate)"]
        D3 --> D4["磁盘数据结构 (目录树 / 文件系统)"]
    end

    M1 -. "同构抽象理念" .-> D1
    M2 -. "Virtualization 思想回归" .-> D2
```

按照这一对应关系：**内存抽象为虚拟内存，磁盘自然抽象为“虚拟磁盘”**。兜了一圈，尽管我们在讲持久化，核心思想依然回到了虚拟化（Virtualization）。

这个“虚拟磁盘”就是我们无比熟悉的**文件（File）**。在现实世界里，“文件”指的是将文字、符号固定在纸张等载体上的信息记录；而在计算机世界里，它被自然地表示为一个可变的字节序列（`vector<char>`）。与物理磁盘买来时容量就固定死（如 128 GB、1 TB）不同，文件是一个**变长**的虚拟磁盘——源码文件可能只有几 KB，而电影文件则高达数 GB；你可以自由擦除、修改中间的字节，也可以通过 `read`、`write`、`lseek`、`ftruncate` 等系统调用操控它。无论是 `hello.c` 还是 `a.out`，在内核眼里都是同一套统一 API 下的字节序列。

---

### 1.3 为什么需要目录树：PID、FID 与图书馆分类法

*(参考时间: 00:07:22)*

当系统里只有寥寥几个文件时，问题还不算大；但一台计算机上往往成千上万个文件共存，我们该如何管理这批庞大的“虚拟磁盘”呢？

回顾一下进程管理：在实现“游戏内存修改器”或 `pstree` 实验时，当我们需要入侵并修改另一个进程（例如 `DOSBox`）的地址空间，我们需要打开 `/proc/[pid]/mem`。其中内核用 **PID（Process ID）** 来唯一标识每一个进程。然而，PID 对程序而言虽然简洁，对人类却极不友好——面对几十万、几百万的随机数字，人脑根本无从分辨哪一个对应哪个程序。所以当时我们的命令行工具不得不去遍历 `/proc`，读取名字并借助 `pidof` 才能反查出对应的 PID。

试想一下，如果文件系统也效仿进程号，给每个文件只分配一个冷冰冰的编号 **FID（File ID）**，以后每次打开文件都得写成 `open(176358, ...)` 而不是 `open("/home/alice/a.txt", ...)`，那人类使用计算机简直是一场灾难。

人类在现实生活中早已解决过类似的问题——**建一座图书馆**！

![南京大学图书馆的分类检索体系](images/shot_00_09_50.avif)

当你走进图书馆想借一本计算机书籍，甚至只是漫无目的地逛逛想找一本小说时，你并不会去背每本书的流水号，而是利用**《中图法》（中国图书馆分类法）**的层次索引结构：先找到 `TP`（自动化技术、计算机技术）大类区，或者先进入文学区、再区分虚构与非虚构、再定位到具体的书架。同一个书架上的书在主题上高度相关，这背后利用的正是计算机科学中极其核心的原理——**信息的局部性（Locality）**。

---

### 1.4 树状分层索引与隐藏文件的“偷懒”实现

*(参考时间: 00:11:00)*

映射到计算机世界中，图书馆的书架分类就变成了**树状分层索引结构（目录树）**。然而，在底层实现上，目录树并不是一张画在纸上的静态树形图，而是一个实打实的**数据结构**。

在终端中进入任意一个目录并执行 `ls -al`，你总会看到两个特殊的条目：`.`（代表当前目录）和 `..`（代表上一级目录）。

```text
.
└── 学习资料
    ├── .
    ├── ..
    ├── .学习资料(隐藏)
    ├── ……
    └── 操作系统
```

如果我们把根目录 `/` 和 `/home` 的数据结构画出来，`/` 有一条名为 `home` 的边指向 `home` 目录对象；而 `home` 目录对象内部，`.` 这条边会悄悄指回 `home` 自己，`..` 这条边则会指回上级目录 `/`；同时 `home` 下还可以包含 `a.txt` 或 `.hello` 这样的文件。

为什么会出现以 `.` 开头的“隐藏文件”呢？讲师一针见血地指出：**隐藏以 `.` 开头的文件并不是操作系统内核的行为，只是早期 UNIX 开发者为了偷懒而糅合出来的一个小设计。**

在操作系统内核的数据结构中，`.hello` 和 `a.txt` 一模一样，都是实实在在存在于目录里的文件，任何程序调用 `open()` 都能直接访问它。所谓的“隐藏”，完全是用户态命令行工具（如 `ls`）在遍历目录时顺手做的一层字符串过滤。

讲师现场展示了从 BusyBox 源码 `busybox/coreutils/ls.c` 中截取的一段核心逻辑，短短几行代码极其“粗暴”地实现了整个隐藏文件机制：

```c
while ((entry = readdir(dir)) != NULL) {  // busybox/coreutils/ls.c
    if (entry->d_name[0] == '.') {
        if (!(option_mask32 & (OPT_a|OPT_A))) continue;
        if (!(option_mask32 & OPT_a) && (!entry->d_name[1] || (entry->d_name[1] == '.' && !entry->d_name[2]))) continue;
    }
}
```

只要目录项名称的第一个字符是 `.`，且用户没有传入 `-a` 或 `-A` 选项，程序就直接 `continue` 跳过不显示。

尽管看似简单，目录树却是一个威力惊人的抽象。讲师分享了一个颇具现代感的日常用法：只要把个人信息、日程轨迹以及学校的《学生手册》（包含旷课处分规定等规范）全部文本化、分门别类地放进目录树里，实际上你就已经把完整的“个人数据库”交给了 AI。每天晚上让 Claude Code 或定时任务（cron job）扫描一遍这些文本，你甚至可以问它一句：“照我今天的上课出勤记录，我会被开除吗？”

---

## 2. 目录树的挂载：让多个存储设备融入同一个世界

*(参考时间: 00:15:32)*

### 2.1 多设备、多分区与无处不在的目录树

*(参考时间: 00:15:32)*

到这里为止，大家已经对单棵目录树非常熟悉了。但当我们退一步思考底层实现时，一个关键问题立即浮现：**一台计算机里绝不止一个存储设备。**

每个物理设备、甚至设备上的每个分区（Partition）都各自承载着一棵独立的目录树：
- 本地的 NVMe 固态硬盘分区：`/dev/nvme0n1p1`（Namespace 1, Partition 1）、`/dev/nvme0n1p2`；
- 刚才看到的 TF 卡分区：`/dev/mmcblk0p1`、`mmcblk0p2`；
- 随时插拔的 U 盘、移动硬盘，本质上也都是一棵目录树；
- 甚至远程网络存储也是一棵目录树——例如讲师自己会将南京大学的网盘 **NJU Box** 通过 **WebDAV** 协议挂载到办公室机器上，每次和学生开完组会，录像文件就会自动同步进那个网络目录树里（讲师还笑着补充，虽然还没来得及把这部分接进自己的 Agent，但这无疑是自动化管理工作与生活的好方向）。

既然世界上到处都是彼此独立的目录树，操作系统设计者首先就要回答：**如何把成百上千棵相互独立的目录树统一组织、管理起来？**

---

### 2.2 Windows 的方案：隐藏对象根路径与盘符历史遗留

*(参考时间: 00:18:27)*

在探究 Linux 的做法前，我们先看看大家日常使用的 Windows 是如何解决这个问题的——其实 Windows 在界面之下隐藏了巨量的复杂性。

在 Windows 内核的视角里，存在一个覆盖**所有操作系统对象**的统一根目录 `\`。不过你在 PowerShell 里输入 `cd \` 时，进入的只是当前工作盘（如 `C:\`）的根目录，并不能进入内核对象空间的真正根 `\`；但通过 Windows 系统 API，程序可以直接引用 `\` 下的各种对象，例如：
- `\Device\HarddiskVolume1`（磁盘卷设备）
- `\Driver\Ntfs`（NTFS 文件系统驱动）
- UNC（Universal Naming Convention）网络路径：`\\server\share`（如 `\\192.168.3.1\...`），在内核中会被转译为 `\Device\LanmanRedirector\server\share`。

如果用 Win32 API 打开物理磁盘设备，代码会像下面这样，其中 `\\.\PhysicalDrive0` 同样是访问设备对象命名空间的特殊路径前缀：

```c
HANDLE hDevice = CreateFile(
    "\\\\.\\PhysicalDrive0", GENERIC_READ | GENERIC_WRITE,
    FILE_SHARE_READ | FILE_SHARE_WRITE, NULL, OPEN_EXISTING, 0, NULL);
```

那我们平时看到的 `A:\`、`B:\`、`C:\` 这些盘符又是怎么回事呢？这是一段从早期 DOS 时代沿袭下来的历史遗留问题：在个人电脑还没有硬盘的年代，`A:` 和 `B:` 分别分配给了第一和第二个软盘驱动器；后来硬盘横空出世，便只能顺延排在 `C:` 盘了。

更精妙的是，在 Windows 真正的对象树中，你看到的 `C:\` 其实是 `\??\C:\`。其中 `\??` 是一个**按用户隔离（per-user）的命名空间**——两个不同登录会话的用户都可以访问同一个表面路径（如某个网络映射盘符或 `\\server\share`），但在内核里会被解析到各自不同的底层目标。Windows 一代代演化下来，为了向后兼容不断打上各种精巧的补丁，普通用户用着盘符开心省事，但如果你要开发一个 Windows 版的 Claude Code 之类的底层工具，就必须和这些路径转义细节打交道。

---

### 2.3 从无到有：最小 Linux 与 `mount` 系统调用

*(参考时间: 00:21:24)*

回到 Linux。我们在之前课程中演示过一个“只有一个文件”的[最小 Linux 系统](https://jyywiki.cn/OS/demos/virtualization/linux-minimal)：编译一个手写的汇编程序 `minimal.S` 并打包进 `initramfs`（Initial RAM File System）。内核启动并完成最小初始化后，内存中只有 `initramfs` 里的这一个文件以及 `/dev/console` 设备，程序运行完甚至可以直接触发内核 panic 退出。

![最小 Linux 启动后只包含 initramfs 与 /dev/console](images/shot_00_22_45.avif)

那么，真实的 Linux 系统是如何从这片荒芜中“长”出一棵庞大目录树的呢？核心靠的就是 **`mount`（挂载）** 系统调用。

`mount` 的语义非常纯粹：**要求传入一个块设备，把该块设备内部包含的那棵目录树，完整地“贴（挂载）”到当前全局目录树的某一个指定目录位置（挂载点）上。** 挂载完成之后，当用户或程序访问这个挂载点路径（例如 `/home/user/Desktop/usb/a.txt`）时，内核会自动路由到该块设备上的目录树中去；对其进行的写入操作，也会真实地落盘到这块设备上。在正式系统的启动阶段，`initramfs` 会定位真正的根块设备、将其挂载，然后通过 `pivot_root` / `switch_root` 完成根目录切换。

---

### 2.4 现场实操：挂载 Windows 98 光盘与 `strace` 探秘

*(参考时间: 00:23:47)*

为了直观展示 `mount` 的威力，讲师在讲台上掏出了一个复古外设——USB 光盘驱动器，里面装着前几节课亮相过的**1998 年购买的正版中文 Windows 98 安装光盘**。

将光驱插入电脑，伴随着轻微的读盘声，`lsblk` 输出中立刻多出了一个块设备 `/dev/sr0`。

![插入 Win98 光盘后 lsblk 识别出 sr0 设备](images/shot_00_24_14.avif)

面对不熟悉的光盘文件系统格式，讲师示范了一个“与 AI 协作探索未知”的好习惯：直接让终端里的 AI 助手检查光盘并补充背景知识。AI 立刻识别出这张 Win98 光盘采用的是 **ISO 9660** 文件系统标准（对于容量更大的 DVD 和蓝光光盘则是 UDF 标准）。就像内存中的二叉树总有一个根节点结构体一样，块设备的一串字节流中同样有标识数据结构起点的魔数（Magic Number）：ISO 9660 规范在设备偏移 `0x8000` 处定义了一个主卷描述符结构体 `struct iso9660_primary_descriptor`，其中 `standard_id[5]` 必须是 `"CD001"`：

```c
struct iso9660_primary_descriptor {
    uint8_t  type;              /* ISO9660_VD_PRIMARY */
    char     standard_id[5];    /* 必须是 "CD001" */
    ...
    char     system_id[32];     /* 系统标识符 (如 "Win32", "LINUX") */
    char     volume_id[32];     /* 卷标识符 (光盘名称) */
    ...
};
```

通过检查二进制数据确认 `0x8000` 处确实存在 `CD001` 标识后，内核的文件系统驱动就能按图索骥地解析整张光盘的目录结构。

![AI 辅助解析 Win98 光盘的 ISO 9660 主卷描述符与 CD001 标识](images/shot_00_25_12.avif)

接着，讲师执行 `mount` 命令将光盘挂载到目录中。由于光盘是只读介质，无法写入，内核发出了提示 `WARNING: write-protected, mounted read-only`。进入挂载目录查看内容，立刻看到了当年经典的两个文件：
- `autorun.inf`：早期 Windows 自动播放的配置文件。当年发售单机游戏光盘时，玩家把光盘放进光驱合上托盘，Windows 读取到它就会自动启动 `autorun.exe` 安装或运行游戏；
- `readme.txt`：直接用 `cat` 打印出来是一堆乱码，因为 1998 年的中文版 Win98 使用的是中文传统编码（GBK/GB2312），而现代 Linux 终端默认使用 UTF-8。只需用 `iconv` 从 GBK 转码到 UTF-8，熟悉的 Windows 98 自述文件便清晰地呈现在眼前。

![挂载 Win98 光盘后转码查看中文自述文件](images/shot_00_27_30.avif)

操作系统课程的核心信条之一就是：**没有任何黑盒魔法，一切机制都可以用工具打开看清。** 讲师顺手使用 `strace` 跟踪完整的 `mount -t iso9660 /dev/cdrom ...` 流程（其中 `/dev/cdrom` 是指向 `/dev/sr0` 的符号链接）。

![使用 strace 跟踪光盘挂载过程中的 ioctl 与 mount 系统调用](images/shot_00_28_40.avif)

因为这张 1998 年的老光盘有些年头、盘面读盘偶有波动，第一次 `strace` 刚好捕捉到了驱动尝试读取失败的过程，反而带来了意外的收获——在 `strace` 日志里清晰地出现了大量 `ioctl` 系统调用：
1. 首先通过 `ioctl` 确认目标是一个块设备；
2. 随后通过 `ioctl` 查询出光盘容量为 306 MB；
3. 接着查询 CD-ROM 驱动器状态（`CDROM_DRIVE_STATUS`），因为读盘超时返回无盘/失败而关闭。

说到 `ioctl`（I/O Control），在块设备模型中，读写数据走 `read`/`write`，而除此之外所有与设备控制相关的杂项 API 全部塞进了 `ioctl` 这一个万金油系统调用里。讲师现场又演示了一个经典命令：`eject`。按下光驱物理按键能弹出光盘，在终端敲 `eject` 同样能让光盘托盘自动弹出——用 `strace eject` 一看，背后果然是先 `open("/dev/sr0")`，紧接着调用一次 `ioctl(..., CDROMEJECT)` 控制硬件弹出！

---

### 2.5 Aside：用回环设备（Loopback）挂载磁盘镜像文件

*(参考时间: 00:31:29)*

刚才我们看到，`mount` 系统调用**强制要求挂载对象必须是一个块设备**。但在即将到来的持久化实验中，大家需要从网上下载一个虚拟磁盘镜像文件 [`fs.img`](https://box.nju.edu.cn/f/0764665b70a34599813c/?dl=1)（实验场景模拟了一张存满照片的相机 SD 卡被误格式化后，如何从原始镜像中把图片重新“捞”回来）。

奇怪的是，在 Linux 终端里我们可以直接用 `mount` 命令把 `fs.img` 这个**普通文件**挂载到目录上，甚至立刻就能在里面看到大量照片！

![挂载 fs.img 磁盘镜像文件并查看其中的图片](images/shot_00_32_03.avif)

一个普通文件明明不是块设备，操作系统是怎么允许 `mount` 把它挂上去的呢？

观察挂载前后的 `lsblk` 输出，你会发现列表中多出了一个名为 **`loop0`** 的块设备。这就是 Linux 提供的**回环设备（Loopback Device）**机制：它在内核中创建了一个虚拟的块设备对象，其驱动程序实现在 [`drivers/block/loop.c`](https://elixir.bootlin.com/linux/latest/source/drivers/block/loop.c) 中——它实现的是块设备的 `loop_mq_ops` 接口，而不是普通文件的 `file_operations`；但当上层文件系统向这个虚拟块设备发起块读写请求时，回环驱动会直接把这些请求**代理（delegate）转发**给底层镜像文件自身的 `struct file_operations` 读写操作（最终再落盘到镜像所在的真实物理块设备上）。

讲师先 `umount` 卸掉已有挂载（首次直接 `strace` 时因为之前已经挂过，命令发现已挂载就直接退出了），然后重新用 `strace` 跟踪一次干净的 `mount fs.img` 流程，并借助 AI 现场剖析 `strace` 日志。

![strace 跟踪挂载 fs.img 时创建 loop0 回环设备的完整系统调用链](images/shot_00_35_55.avif)

整个“普通文件变身块设备并挂载”的幕后流程清晰地展现在我们面前：

```mermaid
sequenceDiagram
    participant Cmd as "mount 命令 (用户态 util-linux)"
    participant File as "fs.img (普通文件)"
    participant LoopCtl as "/dev/loop-control"
    participant Kernel as "Linux 内核 (mount / loop.c)"

    Cmd->>File: "1. 只读打开并探测文件系统格式"
    File-->>Cmd: "识别为 vfat 文件系统"
    Cmd->>LoopCtl: "2. open(\"/dev/loop-control\", O_RDWR)"
    Cmd->>LoopCtl: "3. ioctl(fd, LOOP_CTL_GET_FREE)"
    LoopCtl-->>Cmd: "分配空闲编号 (如 0 -> /dev/loop0)"
    Cmd->>Kernel: "4. 打开 /dev/loop0 并 ioctl(loop_fd, LOOP_SET_FD, img_fd)"
    Note over Kernel: "将 /dev/loop0 的块读写转发给 fs.img"
    Cmd->>Kernel: "5. mount(\"/dev/loop0\", target_dir, \"vfat\", ...)"
    Kernel-->>Cmd: "挂载成功，目录树接入全局命名空间"
```

1. **探测文件系统类型**：内核的 `mount` 系统调用本身不负责猜测格式，如果传错类型会直接拒绝。因此用户态的 [`util-linux`](https://github.com/util-linux/util-linux)（`mount` 命令所属工具包）会先以只读方式打开 `fs.img`，识别出它是一个 `vfat` 文件系统；
2. **申请空闲回环设备**：打开 `/dev/loop-control`，调用 `ioctl(3, LOOP_CTL_GET_FREE)` 向内核申请一个未被占用的编号（比如返回 `0`，对应 `/dev/loop0`）；
3. **绑定镜像文件**：打开 `/dev/loop0`，通过 `ioctl(4, LOOP_SET_FD, 3)` 把镜像文件的文件描述符绑定到 `loop0` 上；
4. **执行真正的 `mount`**：把已经“伪装”成块设备的 `/dev/loop0` 挂载到目标目录。

顺便一提，如果你平时在自己的 Ubuntu 系统里执行 `lsblk`，往往会看到一排 `loop0`、`loop1`、`loop2`……它们大多就是 Snap 等包管理器挂载各种只读软件镜像包的结果。

讲师在这里也感慨了一句：现代 AI 的知识储备实在太丰富了，在 `strace` 分析中，它甚至主动顺带解释了命令行彩色输出的控制字符原理。只要你在提示词（prompt）里让它适当发散、像一位耐心的老师那样讲解底层日志，每次对话都能带来新的惊喜。

---

### 2.6 Filesystem Hierarchy Standard (FHS)

*(参考时间: 00:37:21)*

当系统启动后通过一次次 `mount` 把各个设备的目录树拼接到一起时，大家很快达成了一个共识：根目录 `/` 下面各放些什么内容，最好能有一套“共同语言”，就像图书馆里全馆通用的《中图法》分类规范一样。

这就是 Linux 生态的 **[Filesystem Hierarchy Standard (FHS)](http://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)**。它规定了 `/usr`、`/home`、`/mnt` 等顶层目录的标准化用途，从而让软件安装包和人类用户能够准确预测系统里各种文件与目录的存放位置。尽管随着现代设备和软件形态的演进，FHS 3.0 在某些地方已显得有些过时，但遵循这套标准依然能带来统一且让人安心的跨发行版体验。作为对比，macOS 虽然内核同样源于 UNIX（BSD 分支），但它就并不遵循 Linux 的 FHS 规范。

![Filesystem Hierarchy Standard (FHS) 标准目录结构示意图](images/shot_00_38_05.avif)

---

## 3. 目录树 API：增删改查与链接机制

*(参考时间: 00:38:25)*

### 3.1 目录操作与 Globbing：Agent 的基础技能

*(参考时间: 00:38:25)*

既然目录树已经从无到有建立起来了，操作系统自然要为它提供最基本的“增删改查”系统调用。这些 API 大家在日常编程中已经反复接触过：

```c
int mkdirat(int dirfd, const char *pathname, mode_t mode);
int unlinkat(int fd, const char *path, int flag);
ssize_t getdents64(int fd, void *dirp, size_t count);
```

在终端运行 `strace mkdir 1`，输出里就能清晰地看到 `mkdirat(AT_FDCWD, "1", ...)` 返回 `0`。

在基础的目录遍历 API 之上，命令行工具还提供了极其好用的通配符展开语法糖——**Globbing**（如 `*.conf` 或 `/etc/**/*`）。需要注意的是，如果你直接执行 `strace echo /etc/**/*`，在 `strace` 里是看不到目录遍历过程的，因为作为外壳的 Bash 会先在自己内部把通配符展开成一长串文件路径参数，再传给 `echo`。要想观察真正的内核调用，必须把它包在子 Shell 中运行：`strace bash -c 'echo /etc/**/*'`。此时就能在日志中看到密集的 `openat` 与 `getdents64` 调用——这正是我们在 C 语言里调用 `readdir()` 时内核真正执行的操作。

![使用 strace bash -c 观察 Globbing 背后的 getdents64 系统调用](images/shot_00_40_30.avif)

绝大多数基于目录树的效率工具都建立在同样的遍历原理之上，例如大家常用的模糊搜索器 `fzf`（Fuzzy Finder）。讲师现场演示了一招 Shell 小技巧：用 `fzf` 在当前工程目录里快速模糊选中 `CLAUDE.md` 并直接打开。

![使用 fzf 模糊搜索并打开项目中的 CLAUDE.md 文件](images/shot_00_40_58.avif)

在 `pstree` 实验里，我们手动实现了目录树的递归遍历；而在实际开发与现代 AI 应用中，我们几乎总是需要这类对底层 API 的高效封装（比如 GNU libc 提供的 [`glob()`](https://www.gnu.org/software/libc/manual/html_node/Calling-Glob.html)）。事实上，如今主流 AI Coding Agent 的“四大核心技能”正是：**Read、Write、Grep、Glob**——再加上一个 Bash，几乎就能完成绝大多数系统运维与软件工程任务。

---

### 3.2 硬链接（Hard Link）：多目录项指向同一文件实体

*(参考时间: 00:41:18)*

理解了“目录树是一个由带名字的指针构成的数据结构”这一本质后，一个有趣的设计自然而然地浮现了：既然 `.` 和 `..` 可以让多个目录里的条目指向同一个目录对象，那普通文件是否也可以被多个目录项同时引用呢？

先看一个真实需求：Linux 系统中往往并存着同一个动态链接库的多个历史版本（如 `libc-2.27.so`、`libc-2.26.so`），同时编译好的程序需要统一链接“当前版本的 libc”（即 `libc.so.6`）。如果每次都拷贝一份完整的库文件，不仅浪费 100% 的存储空间，管理起来也很麻烦。

**硬链接（Hard Link）**正是为此而生：它允许在同一个文件系统中，让不同名字（甚至位于不同目录下）的目录项直接指向完全相同的底层文件实体。

讲师在终端中进入临时目录，现场演示了硬链接的行为：
1. 创建 `a.txt`，再用 `ln a.txt b.txt`（底层对应 `link` / `linkat` 系统调用）创建一个指向同一文件的硬链接 `b.txt`；
2. 向 `a.txt` 中写入 `"hello world"`，发现 `a.txt` 和 `b.txt` 的文件大小同时增加，打印 `b.txt` 的内容同样变成了 `"hello world"`；
3. 使用 `ls -li` 查看 inode 编号，发现 `a.txt` 和 `b.txt` 的编号完全一致！而另行新建的 `c.txt` 则拥有一个全新的 inode 编号（`191...`）。

![使用 ls -li 观察硬链接共享相同的 inode 编号与同步修改效果](images/shot_00_43_48.avif)

这说明，尽管我们前面吐槽过直接用 FID 编号面向人类极不友好，但在文件系统内部，**每个文件实体确实都拥有一个唯一的内部 FID（即 inode 编号）**！

正因为多个目录项可以指向同一个文件实体，在 UNIX 中删除文件的系统调用并不叫 `remove`，而叫做 **`unlink`**（如今已统一为更加万能的 `unlinkat`，传入特定标志位也可以用来删除空目录）。每个文件内部都维护着一个**引用计数（Reference Count）**：每多一个硬链接，计数加 1；每次执行 `rm` 调用 `unlink`，只是摘掉当前目录项里的指针并把引用计数减 1。只有当引用计数降到 `0` 时，内核才确认没有任何目录项再指向它，从而真正回收文件占用的数据块。

这也解释了硬链接的两条铁律限制：
1. **不能跨文件系统**：因为 inode 编号只是单个文件系统内部维护的局部实现细节，跨出这个文件系统边界就失效了；
2. **不能链接目录**（除了内核统一维护的 `.` 和 `..` 之外）：一旦允许用户随意给目录创建硬链接，目录树就可能形成**环（Cycle）**。如果一个包含环的子树与根目录断开连接，环内每个目录的引用计数依然大于 0，基于引用计数的回收机制就会彻底失灵，造成永远无法释放的“孤岛内存泄漏”。

---

### 3.3 软链接（Symbolic Link）：存储跳转提示的特殊文件

*(参考时间: 00:45:16)*

硬链接虽好，但既不能链接目录，又不能跨文件系统，在很多场景下不够灵活。于是我们还需要一种类似 Windows“快捷方式”的机制——**软链接（Symbolic Link，符号链接）**。

（顺带一提，讲师专门准备了一份微软官方的 Windows 快捷方式规范文档 [`[MS-SHLLINK]`](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink/) 供有兴趣的同学让 AI 解读。Windows 快捷方式远比想象中复杂：比如你给 U 盘里的文件建了一个快捷方式，今天插进去是 `E:` 盘，明天插另一台设备变成 `F:` 盘，甚至文件被移动或重命名了，快捷方式在一定程度上居然还能智能找回——为了解决一个看似简单的需求，结果引入了远比原问题复杂得多的机制。）

相比之下，UNIX 的软链接设计得极为简洁直白：**软链接本身就是一个独立的文件，只不过里面以纯文本形式存储了一条“跳转提示”（目标文件的相对路径或绝对路径）。** 当操作系统解析路径途中遇到软链接时，就会自动取出这段文本路径拼接到解析过程里，继续顺着新路径往后找。

在课堂演示中，讲师先保留 `a.txt` 的硬链接或内容，随后创建软链接 `symlink` 指向它，并接着演示了软链接与硬链接的本质区别：
- 当用 `rm a.txt`（执行 `unlink`）删除原文件名时，硬链接对应的文件只要引用计数未归零数据就还在；但如果 `a.txt` 被彻底删掉，`symlink` 虽然依然存在且忠实地指向 `../t/a.txt` 这个路径字符串，此时 `cat symlink` 却会报错“找不到文件”（成为悬空链接，路径解析失败）；
- 一旦在原路径重新把 `a.txt` 建回来，`symlink` 立刻又能正常读出内容。

![演示删除原文件导致软链接悬空以及恢复后的路径解析行为](images/shot_00_47_50.avif)

由于本质上只是一段路径字符串替换，软链接**几乎没有任何限制**：它可以跨文件系统、可以链接目录、甚至可以指向自己形成环。

```mermaid
graph LR
    subgraph 硬链接 Hard Link
        H1["目录项 a.txt"] --> Inode["文件实体 (inode 190 / refcount=2)"]
        H2["目录项 b.txt"] --> Inode
    end

    subgraph 软链接 Symbolic Link
        S1["软链接文件 symlink (独立 inode)"] -. "内部存文本路径: ../t/a.txt" .-> H1
    end
```

---

### 3.4 脑洞实验：用符号链接打造 Galgame 引擎（Symlink Game）

*(参考时间: 00:48:05)*

既然符号链接毫无限制、甚至能在目录树中构建出带环的任意有向图（状态机），我们就能用它干出许多超越常规想象的创意——比如，直接用目录和符号链接做成一个文字/图形冒险游戏（Galgame）引擎！这正是讲义中的演示项目 [Symlink Game (`ggmaker`)](https://jyywiki.cn/OS/demos/persistence/ggmaker)。

讲师现场展示了一套由 AI 生成游戏脚本和素材的项目：
1. 在脚本中定义了游戏的各个状态节点（State），以及在每个状态下选择选项 1、2、3 后跳转到哪个新状态（图中允许存在环路）；
2. 执行 `make` 构建后，引擎把每一个游戏状态编译成一个真实目录，目录里的选项则是一个个**符号链接**，分别指向上一级目录下对应的目标状态目录（例如从 `ask_milk` 状态目录 `cd 2` 跳到下一个状态，或者 `cd 1` 跳转到 `../end_sunshine` 结局目录，里面空无一物表示游戏结束）；
3. 随后，讲师在终端中运行 `start.sh`，现场直接在命令行窗口里跑起了带打字机字幕和彩色图像的完整 Galgame！

![终端中基于符号链接状态机运行的 Galgame 引擎演示](images/shot_00_50_15.avif)

最令人拍案叫绝的是，这个“游戏引擎”的底层运行完全依托于 Bash 和操作系统的目录机制：
- 脚本 Hook 了 `cd` 命令，每当玩家选一个选项（比如输入 `cd 2`、`cd 3`），实际上就是在符号链接构成的图里切换工作目录；
- 走进环路里不断选择 `cd 3`，状态就会在 `A -> B -> A -> B` 之间反复横跳；
- 此时运行 `pwd`（Print Working Directory），打印出来的当前路径竟是一条类似 `/.../start/2/3/3/3` 的超长路径——**整个游戏从开局至今的完整选择历史，天然地被编码在了当前工作目录的路径字符串里！**
- 想要读档或“时光回溯”怎么办？根本不需要写存档系统，只需执行 `cd ..`（甚至 `cd ../../..`），瞬间就能精确回退到上一幕或第一幕的初始状态！

讲师还顺带分享了一个小彩蛋：画面里展示的草莓酸奶等二次元图片，是一年前他的一位学生在项目中用生成式模型做的——当时模型在跨帧一致性（Consistency）上还比较粗糙，而如今即便用不算最强的模型搭配 Agentic Workflow，也已经能做到画面元素（例如那杯草莓酸奶）在不同分镜间保持绝对一致，今年该演示项目也已经升级成了 Agentic Design Harness，既能做游戏也能用来自动生成 PPT。只要你手头有一台计算机且理解底层系统调用的机制，你能创造出的东西往往会超乎自己的想象。

---

### 3.5 高级应用：Nix 如何用软链接与持久性数据结构“伪造”文件系统

*(参考时间: 00:52:43)*

如果符号链接能用来拼出状态机，那么把脑洞再开大一点：**我们完全可以用符号链接来“伪造”一整套操作系统软件环境！** 这正是现代包管理器与系统构建工具 **[Nix](https://nixos.org/)** 的核心思想。

传统的包管理器（如 `apt`）采用的是**原地修改（in-place）**策略：安装新版本软件时，必须把旧版本卸载替换掉，还要运行一堆 `postinst` 脚本去修改系统目录里的文件，一旦改坏就很难干净地恢复。

而 Nix 采取了截然不同的函数式包管理（Functional Package Manager）思路：
1. **集中存储与哈希指纹**：把所有软件包的所有历史版本全都集中存放在 `/nix/store/` 下，路径名带上整个构建依赖树的加密哈希指纹，例如：
   `/nix/store/b6gvzjyb2pg0kjfwrjmg1vfhh54ad73z-firefox-33.1`
   同一个系统里可以同时安心躺着 `python-3.11.1`、`python-3.14.9` 乃至 `python-3.15-preview`，互不干扰。
2. **用软链接瞬间组装虚拟环境**：当你需要某个特定环境时（例如 `nix-shell -p python3 nodejs`），Nix 根本不需要原地改写全局目录，只需把指定哈希版本的文件通过**符号链接**批量拼装成 `/usr/bin/python` 和对应的库路径，一个完全确定性（Deterministic）的隔离环境便瞬间诞生，不用了随时销毁，丝毫不影响 `/nix/store` 里的实体文件。

讲师敏锐地指出，这在算法视角下其实就是一个经典的**持久性数据结构（Persistent Data Structure）**！回顾前面学过的原理：**随机读（Random Read） + 只追加写（Append-only Write） = 任意持久性数据结构**。

```mermaid
graph TD
    Store["/nix/store (只增不减 Append-only 存储池)"]
    P1["hash1-python-3.11.1"]
    P2["hash2-python-3.14.9"]
    N1["hash3-nodejs-20"]

    Store --> P1
    Store --> P2
    Store --> N1

    Gen1["Generation 1 环境 (软链接视图)"] -->|symlink| P1
    Gen2["Generation 2 环境 (软链接视图)"] -->|symlink| P2
    Gen2 -->|symlink| N1
```

在 Nix 中，`/nix/store` 就是“只增不减”的底层节点池（当然后续也可按需做垃圾回收），而符号链接就是实现零拷贝路径切换的“随机读指针”。你可以随时查看历史世代并秒级回滚或切换环境测试：

```bash
nix-shell -p $(nix-env --list-generations | grep "3 days ago")
nix-env --switch-generation <gen_id>
```

而在今天这个 AI 时代，你甚至不需要事先背熟 Nix 的官网文档或语法细节——只需记住“符号链接可以零成本伪造出隔离且可回滚的目录树视图”这一底层机制，直接打开 AI Agent 说一句“帮我写个 `shell.nix` 拉起一个隔离的最新版 Python 环境”，它就会自动帮你把配置文件和环境搭建好。

---

## 4. 文件的元数据与扩展属性

*(参考时间: 00:57:55)*

### 4.1 为字节序列赋予“个性”：隐藏文件与 `/proc` 的幻觉

*(参考时间: 00:57:55)*

我们常说“软件是物理世界在信息世界中的投影”。文件虽然在底层抽象成了冰冷的字节数组 `vector<char>`，但人们很快希望每个文件还能拥有自己的**“个性（Personality）”**——也就是附加在数据之外的**元数据（Metadata）**。

就拿前面提到的“隐藏”属性来说，不同系统的设计哲学截然不同：
- **Windows**：在文件右键“属性”面板里提供了实打实的复选框——只读、隐藏、系统等，资源管理器会读取这些明确存储的属性位；
- **UNIX**：走了 quick-and-dirty 的捷径，内核根本不管什么“隐藏”属性，仅约定 `.` 开头的文件由 `ls` 自己过滤掉。理论上你完全可以改几行源码，把 `$` 规定成隐藏前缀，只不过 Java 开了个坏头——编译生成的内部类 `.class` 文件名里全带着 `$` 符号，后来大家也习惯用 `$` 命名，只好继续沿用 `.` 了。

讲师在这里抛出了一段幽默却发人深省的产品思考：当你在电脑上把一个叫 `.学习资料` 的文件夹设为“隐藏”时（大家懂的），你心里真正想要的其实并不是“每次我自己想看也得敲 `ls -a`”，而是这样一条策略（Policy）——**“只有我一个人在用电脑时不要隐藏，只要旁边有别人靠近就立刻自动隐藏！”**

遗憾的是，今天主流操作系统是由人硬编码出来的，内核既判断不了“旁边有没有人”，也无法理解如此复杂的上下文策略，只支持“隐藏 / 不隐藏”这样死板的静态布尔值。但这恰恰说明：**在“赋予文件智能化个性与动态策略”这件事上，计算机系统依然存在巨大的革新机会。**

实际上，操作系统内核早就在另一处展示了“用策略欺骗用户、动态决定文件是否可见”的强大能力——那就是大家在 `pstree` 实验里遇到过的 **`/proc/[tid]`**！

讲师现场找了一个系统里的线程号 `1695` 进行演示：
- 直接执行 `ls /proc/1695` 或 `cat /proc/1695/status` 是完全成功的（甚至能读出它的线程名称 `FooRender2` 之类），`cd /proc/1695` 也能进去；
- 但如果你执行 `ls /proc | grep 1695`，结果却是**空的**——线程目录在目录列表里“隐身”了！

![演示 /proc/1695 可直接访问却在 ls /proc 中不可见的“隐藏”现象](images/shot_01_06_55.avif)

为什么会出现这种诡异的现象？因为 `/proc` 挂载的 `procfs`（`mount -t proc`）根本不是建立在真实磁盘上的目录树，而是一个由代码纯动态捏造出来的**“幻觉（Illusion）”**。

```mermaid
sequenceDiagram
    participant App as "用户程序 (ls / cat)"
    participant VFS as "虚拟文件系统 / 系统调用"
    participant ProcFS as "procfs 内核代码"
    participant KernelDS as "内核进程/调度队列 (task_struct / runqueue)"

    App->>VFS: "openat(\"/proc\") & getdents64()"
    VFS->>ProcFS: "请求读取 /proc 目录项"
    ProcFS->>KernelDS: "临时遍历当前所有活跃进程 (跳过部分子线程 tid)"
    KernelDS-->>ProcFS: "返回 task_struct 列表"
    ProcFS-->>App: "动态构造虚拟目录项结果 (内存里原本并无这些目录对象)"
    App->>VFS: "openat(\"/proc/1695/status\")"
    VFS->>ProcFS: "按指定 tid 查找"
    ProcFS->>KernelDS: "精确查询到该线程 struct task_struct"
    ProcFS-->>App: "现场格式化文本返回 status 内容"
```

在 Linux 内核里，真正存在的数据结构是串联在各个 CPU 运行队列（Runqueue）上的调度实体 `struct task_struct`，内核里平时根本没有提前创建成千上万个 `/proc` 文件对象。只有当你调用 `openat` 配合 `getdents64` 遍历 `/proc` 时，`procfs` 的代码才会临时去扫描系统的进程表，**一边遍历一边现场生成目录项结果返回给你**。既然这些文件本身就不存在，想让你看见什么、不想让你看见什么，完全由内核代码一手决定。

---

### 4.2 解读 `ls -l` 与权限控制机制

*(参考时间: 01:00:00)*

在 UNIX 世界中，使用 `ls -l`（或加上 `-i` 查看 inode 编号）可以直观地看到文件的常规元数据：

```text
$ ls -l example.txt
-rw-r--r-- 1     alice staff 1024 Mar 10 12:34 example.txt
mode       link  owner group size modified     name
```

讲师对比了不同目录的 `ls -li` 输出：在临时文件系统 `/tmp` 下文件 inode 编号很小；而打开日常的 `Downloads` 目录，今天刚下载的镜像文件编号高达 `264095`，能看出文件系统接近顺序分配的规律。

`ls -l` 第一列包含了两个重要信息：
1. **文件类型（Type）**：`-` 代表普通文件，`d` 代表目录（directory），`l` 代表软链接（symbolic link，注意硬链接没有特殊类型标记，因为每个普通文件条目本身就是一个硬链接），`p` 代表管道（pipe），`c` 代表字符设备（character device），`b` 代表块设备（block device）。
2. **权限模式（Mode）**：由三组 `rwx`（读、写、执行，每组 3 个比特）组成，分别对应 **所有者（user）**、**所属组（group）** 和 **其他所有人（other）**。例如八进制 `0o755` 展开为二进制就是 `111 101 101`（`rwxr-xr-x`），代表所有者可读可写可执行，组内成员和其他人只读和可执行。

紧随其后的数字是 **Links（硬链接引用计数）**，再往后则是 **Owner（所有者）**、**Group（用户组）**、**文件大小**、**最后修改时间** 和 **文件名**。

为了演示元数据如何真实影响内核行为，讲师切换到 `root` 身份现场做了一组实验：
- 用 `root` 创建 `a.txt`（其 owner 和 group 默认均为 `root`），并 `chmod 777 a.txt` 放开所有权限，写入文本内容；
- 退回普通用户后，虽然可以读写 `a.txt`，但当试图执行 `chmod -x a.txt` 剥夺执行权限时被系统拒绝——因为普通用户并非该文件的所有者，无权修改其元数据；
- 切回 `root` 执行 `chmod 000 a.txt` 清空全部权限位后，`root` 作为超级用户依然拥有绝对权限可以读写甚至通过加回 `+x` 去执行它；而普通用户在试图打开 `a.txt` 时，用 `strace` 可以看到内核直接在 `open` 系统调用处拦截并返回了 `EACCES (Permission denied)`。

![通过 strace 观察权限不足时 open 系统调用返回 Permission denied](images/shot_01_03_07.avif)

从历史演进来看，早期的 FAT 文件系统（常见于软盘和早期 U 盘）中压根没有 `user`、`group`、`permission` 这些概念——只要把盘插到任何一台电脑上，任何人都可以任意读写。正是 UNIX 系统将这套权限与所有者元数据纳入文件抽象，才支撑起了多用户分时系统的安全隔离基础。

---

### 4.3 扩展属性（`xattr`）与被埋没的 VectorFS

*(参考时间: 01:10:00)*

固定字段的元数据很快又不够用了：如果开发者想在文件上随心所欲地挂上 JSON 类型声明、自定义图标、下载来源 URL、数字签名等任意信息怎么办？

操作系统其实早已提供了这样的机制——**扩展属性（Extended Attributes, `xattr`）**（可通过 `man 7 xattr` 查阅文档），其核心系统调用如下：

```c
ssize_t fgetxattr(int fd, const char *name, void value[.size], size_t size);
int fsetxattr(int fd, const char *name, const void value[.size], size_t size, int flags);
```

本质上，`xattr` 为每个文件额外维护了一个**任意的键值对字典（key-value dictionary）**。现实中很多系统都在悄悄用它：例如 macOS 从互联网下载文件时，会在 `com.apple.metadata`（及隔离属性）中记录文件的下载来源 URL，甚至在下载过程中把进度条状态挂在扩展属性里（普通 `ls` 完全看不到这些隐藏字典）。

讲师在课堂上让 AI 演示如何给 `a.txt` 加上 `user.author`、`user.description` 等扩展属性。AI 熟练地调用 `setfattr` 写入了元数据并校验通过；但紧接着当讲师把 `a.txt` 普通拷贝成 `b.txt`（`cp a.txt b.txt`）时，再读 `b.txt` 的扩展属性竟然全部消失了！

接着讲师询问 AI 该如何带属性完整拷贝，AI 表现得异常谨慎——由于不同环境中 `cp` 工具的实现（如 GNU coreutils 与简化版 toybox）对参数支持程度不同，AI 并没有盲目猜测，而是先打出 `cp --help` 查阅当前系统的文档，然后才准确给出 `cp --preserve=xattr`（打包时也可使用 `tar --xattrs`）来保留扩展属性。

![AI 先查看 cp --help 确认参数支持后再用 --preserve=xattr 保留扩展属性](images/shot_01_13_15.avif)

`xattr` 本身有着极佳的想象空间。讲师展示了一个令他非常欣赏却“好用不火”的开源项目——[**VectorFS**](https://vectorvfs.readthedocs.io/en/latest/)（为文件系统建立向量索引）。借助它，你可以直接在命令行里写出一句极其优雅的语义检索管道：

```bash
vfs search cat static/Photos/ | claude -p --summary
```

在海量照片中直接按语义搜索“猫”，再交给 `claude` 总结筛选，这种 UNIX 管道式的可组合能力岂不是比 iPhone 自带的 Photo Search 好用得多？讲师甚至预测，就像如今 Coding Agent 拥有 `grep`、`glob` 和 LSP（Language Server Protocol）一样，基于文件系统扩展属性的智能搜索，迟早也会成为 Agent 的原生标准工具之一。

那为什么如此好用的 `xattr` 几十年来一直没能真正普及火起来呢？讲师指出了它**致命的架构缺陷**：

**扩展属性是后来硬打上去的补丁，并非所有文件系统都支持，导致兼容性奇差。** 试想你把一个精心打满 `xattr` 标签的文件拷进一个 FAT 格式的 U 盘里，拿到另一台电脑编辑一下再拷回来——由于 FAT 压根不支持 `xattr`，拷贝工具总不能每次都弹窗“警告！扩展属性即将丢失，是否继续？”把用户逼疯，于是只能**静默地（silently）将扩展属性全部丢弃**。一来一回跑两趟，文件的关键元数据就不知不觉蒸发了。这给系统工程落地带来了极大的麻烦（讲师笑着立了个 flag：虽然现在还不知道为啥没火，但他坚信这种思路迟早有一天会火）。

---

### 4.4 细粒度访问控制列表（ACL）

*(参考时间: 01:16:15)*

除了扩展属性，有时传统 `user / group / other` 的三段式权限模型也会显得过于粗糙。比如你遇到这样一个需求：“我希望系统里**所有人**都能访问这份文件，唯独不许 `jyy`（或者唯独不许你爸）看！”用传统的用户组来折腾就非常别扭，往往需要专门反向建一个不包含特定人员的组。

为此，Linux 提供了更精细的**访问控制列表（Access Control List, ACL）**机制，格式为 `[d:]:name:perms`，常用命令行工具包括：

```bash
setfacl -m u:jyy:--- file
getfacl file
```

课堂末尾，AI 助手还顺势提出了一个深刻的问题（让讲师都称赞“问得太好了”）：用 `rsync` 同步服务器时 `xattr` 还在不在？以及更进一步——我们能否用 ACL 拒绝某个特定用户，甚至拒绝 **`root`** 访问？

讲师从操作系统设计者的第一性原理出发给出了回答：在操作系统设计中，**`root`（UID 0）必须拥有凌驾于常规检查之上的绝对权限**。试想如果允许普通用户创建一个连 `root` 都无法读取和删除的文件，只需不断往磁盘里塞满垃圾文件，哪怕拥有最高权限的管理员也束手无策，整个系统就会被彻底堵死。因此，内核中 `root` 会绕过常规的权限校验检查（随后课程中也会专门用一整讲系统介绍 Access Control）。

![关于 ACL 与 root 权限边界的终端实验与验证](images/shot_01_18_05.avif)

---

### 4.5 总结与方法论：在未知领域进行有质量保证的工程实践

*(参考时间: 01:18:30)*

在本讲的最后，讲师并没有要求大家去死记硬背 `setfattr`、`setfacl` 或 `loop_ctl` 的具体参数旗标。毕竟人类大脑不可能装下成千上万个冷门命令行选项，一段时间不用自然就会忘记。

在课程收尾处，结合本讲义中的思考，讲师点明了现代计算机学习与工程实践真正核心的方法论——**“在没有直接经验的领域（如陌生语言、技术栈、框架等）进行有质量保证的编程工作”**：

1. **建立正确的概念地图与边界直觉**：你只需要牢记几个核心事实与系统保证——例如“文件上可以挂载任意扩展属性，但跨文件系统拷贝时容易丢失”、“如果未来要开发一个类似‘飞书文档’的在线协作系统，操作系统里原本就有细粒度 ACL 这样的成熟抽象机制”。
2. **工作在抽象层上，用概念去启发 AI**：当真正需要动手解决某个陌生领域的问题时，你知道“这件事是可行的”以及“它背后的系统机制和保证是什么”，就能准确地在提示词里启发 AI 调用正确的原语并将其稳健地集成到系统中。

> **编者说明**：在官方书面讲义的“面对未知”小节中，讲师还结合 Scaling Law 与英国数学家 Timothy Gowers 提出的 *Kolmogorov complexity modulo experts* 进一步阐述了信息检索的演进趋势——传统图书馆依赖人工索引（就像目录树本身也是一种妥协），而今天“一本书的内容就是它自己的索引”，路径索引正逐步演进为结构化通配检索（`wildcard & globbing`），并最终走向基于内容的智能语义检索。

总而言之，目录（链接）与文件（字节序列对象）的简洁抽象赋予了我们组织管理万物的能力；而对挂载、链接与元数据的深入理解，则让我们既能用好现有的系统，也能在 AI 时代游刃有余地构建出更聪明的工具。

---

## 附：官方参考与延伸阅读

1. **块设备挂载与最小系统**（对应第 2 节）
   - [util-linux 开源仓库](https://github.com/util-linux/util-linux)（包含 `mount`、`lsblk` 等系统工具实现）
   - [最小 Linux 系统演示 (linux-minimal)](https://jyywiki.cn/OS/demos/virtualization/linux-minimal)
   - [Linux Kernel 命令行参数文档 (kernel-parameters)](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html)
   - [实验磁盘镜像 `fs.img` 下载](https://box.nju.edu.cn/f/0764665b70a34599813c/?dl=1)
   - [Linux 内核回环块设备驱动源码 `drivers/block/loop.c`](https://elixir.bootlin.com/linux/latest/source/drivers/block/loop.c)
   - [Filesystem Hierarchy Standard (FHS 3.0)](http://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
2. **目录树 API、链接与虚拟环境**（对应第 3 节）
   - [Globbing 演示 (jyywiki)](https://jyywiki.cn/OS/demos/persistence/globbing)
   - [GNU C Library `glob()` 手册](https://www.gnu.org/software/libc/manual/html_node/Calling-Glob.html)
   - [Windows Shell Link (.LNK) 快捷方式二进制格式规范](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-shllink/)
   - [Symlink Game 演示 (`ggmaker`)](https://jyywiki.cn/OS/demos/persistence/ggmaker)
   - [Nix 函数式包管理器官网](https://nixos.org/)
3. **文件元数据与扩展检索**（对应第 4 节）
   - [VectorFS 官方文档](https://vectorvfs.readthedocs.io/en/latest/)
4. **推荐教材阅读**（*Operating Systems: Three Easy Pieces*）
   - 第 37 章：Files and Directories
   - 第 53 章：Intro Security（不在考试范围）
   - 第 54 章：Authentication（不在考试范围）
   - 第 55 章：Access Control

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
