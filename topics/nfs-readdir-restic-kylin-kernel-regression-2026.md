# NFS 大目录 READDIR 流量异常：Restic 备份卡滞与麒麟内核差异（2026-12）

> 状态：**生产网络异常已通过终止残留备份进程恢复；直接原因已验证；NFS 客户端内核性能回归 / 补丁回移完整性仍待厂商及对照实验确认。备份恢复与最后有效恢复点尚未验证。**
> 本文是脱敏现场复盘及可复用排障手册。仓库公开，不记录真实地址、主机名、业务编号、存储桶、仓库地址、密码或原始截图；以下以数据库/NFS 服务端 S、原备份虚拟机 A、新备份虚拟机 B 和示例路径代称。文末附可直接交麒麟厂商的材料。

## 1. 现场背景与结论

- 原备份机 A 对同一业务文件范围的备份通常约两个多小时完成。2026-12-11 迁至普通虚拟机 B 后首次任务即卡滞；12-22 排查时累计 11 次备份未成功，至少 5 个平台已判失败的 Restic 进程仍未退出，启动日期分别为 12-11、12-14、12-15、12-17、12-21。
- Oracle 数据库服务器 S 同时提供 NFS 服务。bond0 长期约 40–55 MiB/s 出向流量，入向相对很小；同一物理网卡与 bond 接口的计数不可重复相加。
- 同步采样将主要流量定位到一个本地 TCP 2049 的 NFS 连接，约占 bond0 发送量 94%；其 NFS 文件 READ 字节和 TCP 重传字节在该段采样中均不增长。NFSv4 的 READDIR 操作主导服务端请求。
- 客户端经 VPC Gateway SNAT，服务端看到的对端地址不是原始客户端。通过服务端 `/proc/fs/nfsd/clients/*/info` 中 NFSv4 客户端标识与 NAT 后连接端口匹配，找到真实的普通备份虚拟机 B，而非 K8s 宿主机或 Pod；随后在 B 的 NFS 挂载参数与 mountstats 交叉验证。
- B 上单个 NFS 挂载持续约 48 次 READDIR/s、48 MiB/s 接收量，单次回复约 1 MiB。5 个 `/opt/burpagent/restic` 备份进程（均为 Restic 0.16.4，通过 rclone 对接对象存储）同时持有同一大目录 `dz_log` 的只读 NFS 目录描述符；该目录 `ls -l | wc -l` 输出 3,307,095 行（含 total 等，非严格文件数）。连续采样描述符 `pos` 未变化；最早任务的同一线程连续三次停留在 NFS READDIR 调用链。
- **终止残留备份进程后，数据库服务器网络流量下降（用户现场确认）。** 由此确认残留备份任务是本次网络异常的直接原因。不必重启数据库、清理源文件、强制卸载 NFS 或安装新工具。
- 尚未确认：具体是哪项内核修改造成遍历长期不前进、目录是否持续修改/缓存失效、是否存在相同 cookie 的重复请求、各任务实际贡献比例、清理后所有子进程/仓库锁是否消失、迁回旧机是否成功完成新备份。累计统计也不等于故障窗口精确总流量。

## 2. 新旧环境对照与原始计数

| 项目 | A（历史正常） | B（现场异常） |
| --- | --- | --- |
| OS | Kylin Linux Advanced Server V10 (Sword) | 同左 |
| `uname -r` | `4.19.90-25.22.v2101.ky10.x86_64` | `4.19.90-25.54.v2101.ky10.x86_64` |
| Restic / Go | 0.16.4 / go1.21.6 linux/amd64 | 同左（版本相同不保证二进制完全一致） |
| 内存 | 30 GiB，available 28 GiB | 15 GiB，available 12 GiB |
| NFS | v4.0、TCP、只读、hard、noresvport | 同左 |
| rsize / wsize | 1048576 / 1048576 | 同左 |
| timeo / retrans / sec | 600 / 2 / sys | 同左 |
| `caps: dtsize` | **32768（32 KiB）** | **1048576（1 MiB）** |
| `READDIR` 累计操作数 | 1,798,948 | 43,183,340 |
| `READDIR` 累计接收字节 | 35,647,342,248 | 45,241,530,000,392 |
| 累计平均每操作接收量 | 19,816 B（19.35 KiB） | 1,047,662 B（1023.11 KiB） |

两份 mountstats 原始 per-op 行（不含环境标识）：

```text
A: READDIR: 1798948 1798948 0 316614548 35647342248 15291 2675789 2987765
B: READDIR: 43183340 43183340 0 7600267804 45241530000392 278611 918934584 920592873
```

在所见的 mountstats 格式中，`READDIR:` 后依次为操作数、传输次数、major timeout、发送字节、接收字节、排队时间、RTT、执行时间（后三项累计 ms）；不同 statsvers 可能增加字段。`awk` 的 `$2` 是操作数，`$6` 是 RPC 接收字节。两机累计计数起点未知，不直接比较总量来证明故障；实际 dtsize 增大 32 倍，累计平均响应大小约增大 52.87 倍。B 的接收量约 45.24 TB（十进制），并非已经备份的业务文件大小。

B 的短时样本（假设照片对应连续 2 秒刷新）：READDIR 43,079,192 → 43,079,285 → 43,079,384；对应接收量分别增长约 97.52 MB 和 103.81 MB，平均 48 MiB/s、48 次/s。服务端 2 秒区间 READDIR 分别约 76、101、88 次，文件 READ 分别 0、0、5 次；一次纯目录扫描样本中 RPC calls=76、PUTFH=76、READDIR=76、READ=0。

最早任务线程连续三次采样到以下调用链（自用户态入口向内核函数列出）：

```text
__x64_sys_getdents64
ksys_getdents64
nfs_readdir
nfs_readdir_xdr_to_array
nfs4_proc_readdir
_nfs4_proc_readdir
nfs4_call_sync_sequence
```

`sar -B 1 5` 中 `pgscank/s`、`pgscand/s`、`pgsteal/s`、`majflt/s` 均为 0；未见当时的系统级页回收压力，不排除其他时间段的压力、主动缓存失效或并发影响。目录 pos 不变且相同线程反复采到该栈，是遍历迟迟不能有效推进的重要线索，但不是同一次 syscall 从未返回或 cookie 循环的严格证明。

## 3. 可复用的低侵入跨层诊断流程

核心路径：网卡增量 → TCP 四元组增量 → NFS 操作 → NAT 后真实客户端 → NFS 挂载计数 → 进程 FD → 线程栈 → 内核变更 → 终止验证。优先读 proc/sysfs，比较同一时间窗的增量，不仅看累计量或 TCP `send` 估算带宽。

### 3.1 服务端定位网卡和连接

```bash
sar -n DEV 2 5
ip addr show bond0
cat /proc/net/bonding/bond0
ss -tinp src "$SERVER_IP"
ss -tnp 'sport = :2049'
```

`SERVER_IP` 替换为高流量网卡的地址。`ss -p` 通常需要相应进程权限；内核 NFS server 的 socket 即使 root 也可能没有普通进程 PID。通过两次采样 `bytes_sent`/`bytes_acked` 计算实际发送/确认增量；`send`、`delivery_rate` 不是持续实时速率。保留完整四元组，避免连接重建、多个连接或不同网卡地址混淆。

已定位疑似 NFS 对端后，同步观察（先设置 `NAT_IP`）：

```bash
watch -n 2 "cat /sys/class/net/bond0/statistics/tx_bytes; grep '^io ' /proc/net/rpc/nfsd; ss -ti dst $NAT_IP sport = :2049 | grep -oE 'bytes_sent:[0-9]+|bytes_retrans:[0-9]+'"
nfsstat -s -4 -Z2
```

服务端 `io` 两个计数是文件读取/写入字节，不包括所有 NFS RPC 响应；部分旧内核计数还可能回绕。READDIR 可批量返回目录名和属性，不要求 READ 增长。短窗口 `bytes_retrans` 不变仅排除该窗口 TCP 重传造成大量流量，不能排除应用/RPC 层重复请求。`nfsstat -Z2` 输出增量；服务端统计是全局的，必须和客户端挂载增量交叉验证。

### 3.2 NAT 环境识别真实 NFS 客户端

```bash
grep -H -E '^(address|name|clientid):' /proc/fs/nfsd/clients/*/info
```

在服务端 root 下按 NAT 后 IP:port 关联 `address`，查看同一客户端的 `name`/clientid（Linux NFSv4 客户端标识经常含主机名）。这是客户端提供的标识，不是可信的认证身份；须到对应主机核对挂载和实时计数。如果内核未提供此接口或标识不可靠，让网络管理员查对应 SNAT 会话原始四元组，必要时在 Gateway NAT 前接口短时抓取仅目标 NFS 请求；DPDK/硬件转发需厂商支持。NFSv4 COMPOUND 中 READDIR opcode=26；Wireshark 可查看 PUTFH 文件句柄、cookie/maxcount 和响应 EOF，确认是否反复请求相同目录/进度。cookie 是不透明书签，不是文件序号；抓包本案未实施，业务报文不可上传公开仓库。

### 3.3 客户端/Pod 内定位挂载

```bash
findmnt -t nfs,nfs4
awk '/^device /{s=$2;m=$5} /READDIR:/{print s,m,$2,$6}' /proc/self/mountstats | sort -k4,4nr | head
awk '/^device /{s=$2;m=$5} /READDIR:/{print s,m,$2,$6}' /proc/self/mountstats
```

重复采样看每个挂载的 delta ops、delta bytes/s；按源 export 或挂载点过滤，不要依赖最后一行。K8s 内多个 Pod/容器可能共享同一 NFS 客户端、挂载或 superblock 计数；Pod 网络监控也未必包含宿主机内核发出的 NFS 流量。本案先排查多个挂载该共享的 Pod，采样期间没有匹配高流量增量，最终由服务端 NFSv4 client identity 找到独立虚拟机。

### 3.4 定位进程及线程

在真实客户端 root 下：

```bash
ls -l /proc/[0-9]*/fd/* 2>/dev/null | grep dz_log
ps -p "$PID" -o pid,ppid,stat,etime,comm
watch -d -n 2 "grep '^pos:' /proc/$PID/fdinfo/$FD"
grep -HE 'nfs|readdir|getdents|iterate_dir' /proc/$PID/task/*/stack
ps -L -p "$PID" -o pid,tid,stat,wchan:32
```

变量 PID/FD 需替换为现场值；对所有可疑 PID 重复。FD/pos 仅表示持有目录和遍历位置，不能测量 NFS 字节数；NFS RPC 可能发生在一次尚未返回的目录遍历调用内部。Restic 是 Go 多线程程序，应看所有线程而非主线程。必要时经过评估短时使用 bpftrace/perf 观测 `nfs4_proc_readdir` 或 `getdents64`（后者也捕获本地目录）；仅对已确认的 PID 用 `strace -f -y -e trace=getdents64`，生产环境先评估 ptrace 影响。不要在百万条目目录反复执行 `ls -l`、`du -sh`、递归 find/lsof +D；读取 proc 不会主动扫描该 NFS 目录。

注意：`ps -ef`/`/proc/*/cmdline` 可能含父级 shell 中明文密码，优先 `ps -o ...comm`，必要的参数记录仅保留脱敏后的备份模式、版本、源范围及无敏感选项；原现场有凭据暴露风险，应按内部流程评估轮换。

### 3.5 对照内核与挂载

```bash
uname -r
cat /etc/os-release
free -h
sar -B 1 5
rpm -q --changelog kernel-$(uname -r) | grep -iE 'nfs|readdir|cookie'
rpm -q --changelog kernel-$(uname -r) | grep -E '438543|442990'
awk '/^device /{f=($2~/example-export$/)} f&&/caps:|READDIR:/' /proc/self/mountstats
```

最后一行中的 example-export 为示例 export 后缀，按实际替换。`caps: dtsize` 是目录读取缓冲区实际值；不同内核即使 `rsize` 相同也可能有完全不同的 dtsize。查看 Restic 版本、命令参数、仓库是否相同、任务范围及内存/网络条件；`--no-scan` 仅禁用预估进度的扫描，不等于备份不遍历目录；`--no-cache` 指 Restic 自身缓存，不是 NFS 页缓存。

## 4. 内核变更线索与根因边界

B 的 RPM changelog 中，任务 `438543` 与 `442990` 对应一组 NFS 客户端 READDIR 优化（以下按现场输出列出）：

```text
fs: add a new SB_I_NOUMASK flag
NFS: Further optimisations for 'ls -l'
NFS: Support larger readdir buffers
NFS: Remove unnecessary kmap in nfs_readdir_xdr_to_array()
NFS: Clean up nfs_readdir_page_filler()
NFS: Clean up directory array handling
nfs: pass the correct prototype to read_cache_page
NFS: Clean up readdir struct nfs_cache_array
NFS: Replace zero-length array with flexible-array member
NFS: Ensure contents of struct nfs_open_dir_context are consistent
NFS: Use the 64-bit server readdir cookies when possible
nfs: optimise readdir cache page invalidation
```

A 同样的 changelog 关键词检索无输出；这不是 A 缺少某补丁的证明。B 上述任务组没有显示如下配套处理，亦不能证明 B 实际源码缺失：保存超出单缓存页的 READDIR 结果、空缓存中直接按非零 cookie 发起 uncached readdir、减少 uncached RPC 和不重新读整个 page cache 查找下一 cookie、目录 verifier 竞争修复等。

公开上游证据：

- [2020 年 Readdir enhancements v5 系列（22 patches）](https://lore-kernel.gnuweeb.org/linux-nfs/CALF%2BzOnvne6xyKSTbzkYBcJXfeCKwgc9nmdo4Hzz60dUE-sJog%40mail.gmail.com/T/)：增大 READDIR RPC 的同时改造目录缓存以保留整个响应；关注 `Don't discard readdir results` 及上下游依赖。
- [1a34c8c9a49ee10ccaf91091ddd98c25e4d567dd](https://git.zx2c4.com/linux-dev/commit/fs/nfs/client.c?id=1a34c8c9a49ee10ccaf91091ddd98c25e4d567dd)：`Support larger readdir buffers`，将上限提升到 1 MiB，保留 dtsize 不超过 rsize 的限制。
- [794092c57f89c2c833da00f82f38a0afcb4033bc](https://mirror.iscas.ac.cn/git/git.kernel.org/pub/scm/linux/kernel/git/stable/linux/-/commit/794092c57f89c2c833da00f82f38a0afcb4033bc)：目录变化使缓存失效时，旧算法重新线性读取查找 cookie，百万级目录不具扩展性；为空缓存、非零 cookie 加入 uncached readdir 启发式。
- [2022 年相关历史：728dd0ab、f648022f 等](https://mirror.iscas.ac.cn/git/git.kernel.org/pub/scm/linux/kernel/git/stable/linux/-/commits/67f4b5dc49913abcdb5cc736e73674e2f352f81d/include/linux/nfs_fs.h)：缓存页失效后的恢复与基于 cookie 的页索引优化。
- [SUSE 2024 公告 SUSE-SU-2024:2893-1 / bsc#1226662](https://www.suse.com/support/update/announcement/2024/suse-su-20242893-1/)：多项大缓冲区、保留结果、目录 cookie、缓存及 verifier 相关修复被一起列出。仅用于帮助麒麟核对源码及依赖，不意味着不同厂商内核缺陷相同。
- [nfs-utils mountstats 实现](https://github.com/linux-nfs/nfs-utils/blob/master/tools/mountstats/mountstats.py)：用于核实 per-op 计数解释。

判断：新内核的大缓冲区已实际生效，解释了每次 RPC 约 1 MiB 以及持续高网络量；但增大缓冲区应有助于减少正常遍历 RPC 次数，不能独自解释 11 天未结束。重点怀疑其配套缓存/恢复 cookie 逻辑、并发遍历及目录更新条件下的行为回归，尤其需要核查回移补丁依赖。不能把 changelog 未出现当成补丁缺失，也不能把 SUSE 公告当成麒麟已知缺陷。备份平台超时失败后不清理进程是独立且已经观察到的放大因素。

## 5. 处置与验证建议

现场平台任务已经失败，清理指定 5 个 Restic 进程后流量下降，直接因果闭环。具体使用了何种信号未记录，不假设全进程树或仓库锁已清理。

复用时先暂停新增任务并核实目标 PID/命令/父子关系，优先平台正常取消；失败残留可先发送 `SIGINT`，再对确认仍残留且允许强制终止的目标发送 `SIGKILL`。核查对应 rclone 与父 Shell，不能全局 `killall`；D 状态不可中断等待可能延迟退出。只读源不应被修改，但未完成备份可能残留对象与锁，历史恢复点应实际核验，不贸然执行 `unlock --remove-all`、`prune` 或删除对象。确认服务端 bond0 和 READDIR、客户端 mountstats 增量下降。

生产优先恢复有效备份：核对最近成功快照/恢复点和恢复验证，评估临时迁回 A、仅运行一个任务并监控；该措施尚未现场验证。长期整改：同源任务互斥/超时终止完整进程树、失败告警、恢复点新鲜度监控；按业务保留策略分日期拆分超大日志目录，清理前需审批和核实文件用途。

建议受控 A/B 实验（非已实施）：

| 实验 | 内核 | dtsize | 并发 | 目的 |
| --- | --- | --- | --- | --- |
| A | 25.22 | 32 KiB | 1 | 重建正常基线 |
| B1 | 25.54 | 1 MiB | 1 | 单任务能否复现 |
| B2 | 25.54 | 32 KiB | 1 | 限制大缓冲区是否改善 |
| B3 | 厂商提供修复版 | 1 MiB | 1，再受控增加 | 验证修复与正确性 |

保持源目录/文件变化、备份范围、仓库基线、内存及网络可比；独立测试 VM 优先，先用非生产同规模测试目录做有界单次遍历验证。记录实际完成时间、NFS READDIR 请求和字节增量、目录进度及备份/恢复正确性；设置时间和流量停止条件，不能再次在生产反复扫描百万条目。

上游 `dtsize <= rsize` 提供一个待验证的绕过方向：新建隔离只读 NFS 挂载，设置 `rsize=32768`，用 mountstats 检查实际生效 dtsize；它也会影响普通 READ 吞吐。不要直接在活动挂载上 remount 或假定另一个挂载使用新参数（默认 sharecache 可能共享既有挂载配置）。如需更改现有挂载，应在正常退出任务后经过审批并重新挂载；如测试需要独立缓存，优先隔离 VM，避免同一业务挂载的缓存不一致风险。若 B2 正常而 B1 异常，支持大缓冲区相关回归，但不能单独指明哪一补丁；若两者均异常，则需扩大调查。

---

## 6. 发给麒麟厂商的技术报障材料（可直接复制）

### 标题：麒麟 V10 4.19.90-25.54 内核 NFSv4.0 大目录 READDIR 持续高流量、Restic 备份长期卡滞，申请核查回移补丁及修复方案

**问题描述与影响**

2026-12-11 将原本约两个多小时可完成的文件备份任务由旧麒麟 V10 备份机迁移至新麒麟 V10 备份机后，第一次备份即出现长期卡滞。截至 12-22，累计 11 次任务未成功，至少 5 个已失败的 Restic 进程仍残留，最早运行约 11 天。生产 NFS 服务端（同时承载数据库）持续产生约 40–55 MiB/s 出向流量，客户端单挂载实测 READDIR 接收约 48 MiB/s、48 次/s，累计接收达 45.24 TB（累计统计，非业务文件大小或严格故障期间总量）。清理残留备份进程后服务端流量明显下降。备份恢复点尚待核验。

**环境及对照**

- OS：Kylin Linux Advanced Server V10 (Sword)，x86_64；原机 `4.19.90-25.22.v2101.ky10.x86_64`，新机 `4.19.90-25.54.v2101.ky10.x86_64`。
- 两机 Restic 均为 0.16.4、go1.21.6、linux/amd64，经 rclone 接入对象存储，NFSv4.0 TCP 只读挂载；参数均为 `ro,relatime,vers=4.0,rsize=1048576,wsize=1048576,namlen=255,hard,noresvport,proto=tcp,timeo=600,retrans=2,sec=sys,local_lock=none`（地址字段省略）。
- 原机内存 30 GiB，新机 15 GiB，采样时新机 available 12 GiB；`sar -B 1 5` 的页扫描、页回收和主缺页指标均为 0。
- 源端同一个超大日志目录（约 330 万条目），具体文件变更频率待确认。原机历史正常，新机异常；其余环境变量仍需进一步控制。

**已采集的关键证据**

```text
原机 25.22: dtsize=32768
READDIR: 1798948 1798948 0 316614548 35647342248 15291 2675789 2987765
新机 25.54: dtsize=1048576
READDIR: 43183340 43183340 0 7600267804 45241530000392 278611 918934584 920592873
```

新机每操作平均接收约 1,047,662 B，实际 dtsize 为原机 32 倍；短时采样中 READDIR 增量与服务端 TCP 2049 连接发送量吻合，同窗文件 READ 字节和 TCP 重传字节没有增长。5 个 Restic 进程持有同一目录描述符，pos 在观察期内不变；最早进程的同一线程三次采样重复出现以下内核栈（从内核较深函数向 syscall 入口）：

```text
nfs4_call_sync_sequence
_nfs4_proc_readdir
nfs4_proc_readdir
nfs_readdir_xdr_to_array
nfs_readdir
ksys_getdents64
__x64_sys_getdents64
```

**内核线索**

25.54 的 RPM changelog 中，`task:438543`、`task:442990` 包含 `Support larger readdir buffers`、`Further optimisations for 'ls -l'`、64-bit readdir cookie、目录缓存失效、目录数组、页填充与 XDR 解析等修改（完整 12 项见本文第 4 节）。25.22 的相同关键词检索无输出。上游 `1a34c8c9a49ee10ccaf91091ddd98c25e4d567dd` 将 READDIR 缓冲区上限放大至 1 MiB；`794092c57f89c2c833da00f82f38a0afcb4033bc` 针对大目录遍历时缓存失效后的 cookie 查找，另有 2022 年 `728dd0ab` 等页缓存优化。SUSE 2024 年 bsc#1226662 公告亦集中列出了相关缓存与大缓冲区修复，仅供对照。

初步怀疑 25.54 的 NFS READDIR 大缓冲区与目录页缓存/cookie 处理在百万级目录、并发扫描条件下产生性能回归或回移依赖不完整；目前没有获取麒麟对应源码，未证明存在特定缺失补丁，亦未通过抓包证明相同 cookie 反复请求。请勿将推断视为已确认内核缺陷。

**请厂商协助**

1. 核查上述两个内部任务对应的完整源码变更、补丁顺序和依赖；比较 25.22 与 25.54 的 `fs/nfs/dir.c`、`fs/nfs/client.c` 及相关 XDR 代码，特别是大块 READDIR 结果是否全部缓存、页缓存失效后 cookie 搜索恢复、verifier 一致性及重复 RPC。
2. 确认上述上游修复（含 Don't/Do not discard readdir results、Reduce number of RPC calls when doing uncached readdir、Do uncached readdir when we're seeking a cookie in an empty page cache、Don't/Do not re-read the entire page cache to find the next cookie）及等价修复是否已纳入；请提供具体提交/补丁编号或源码证据。
3. 提供可用的已修复内核版本、补丁/更新包和受支持的临时规避方案；确认能否通过 `rsize=32768` 让 dtsize 回落至 32 KiB，以及对普通文件读取的影响。
4. 指导在受控环境复现：NFSv4.0 只读、百万级目录，比较不同内核、缓冲区、单任务及并发任务，记录 cookie/maxcount/响应 EOF、RPC 字节数、目录进度、调用栈和遍历正确性；明确还需采集的 tracepoint、日志或调试信息。

附件建议（通过厂商受控渠道另行提供）：脱敏的新旧 uname/mount/mountstats，两个 task 的完整 changelog，服务端及客户端同步采样，线程调用栈，备份任务时间线与流量恢复曲线。不要附含明文 Restic/rclone 密码的 `ps -ef` 原图。当前生产流量已通过终止任务恢复，尚未实施内核降级或 rsize 对照测试。

## 7. 后续更新条件

迁回旧机的实际备份结果、B1/B2 对照、厂商源码分析或修复包上线后，更新本篇及专题索引的结论状态；在此之前保持“直接原因确认、技术根因待证”。不创建总结类 Issue。
