# WSL 2 跨盘迁移如何保留 Codex 会话？更新遇到 403 怎么查？

2026-12-24，Windows 11 / AlmaLinux 9.8。`alma-tm-lab` 已从 C 盘迁到新增的 D 盘 NVMe。WSL 原生 `--move` 保留了发行版名称和注册 GUID，首次启动正常，Windows 端 **46/46 个未归档主会话**的 ID、项目和主机关联与迁移前一致。

**最重要的顺序**是先停写、做冷备份，再更新 WSL 并迁移。正式盘搬到 D 盘后，**第一次启动之前**核对注册路径和整盘 SHA256。启动后 Linux 会写盘，此时用登录身份、项目状态和会话关联验收。

[更新出现 403，直接看排查步骤](#更新-wsl-时遇到-403) · [开发环境总览](./windows-wsl-vscode-codex.md)

## 区分源目录、冷备份和运行目录

| 角色 | 本次 Windows 目录 | 迁移后状态 |
| --- | --- | --- |
| C 盘原目录 | `C:\wsl_backup\alma-tm-lab` | 只剩 `shortcut.ico`，已保留 |
| D 盘冷备份 | `D:\wsl_backup\_rollback\alma-tm-lab` | 保留停机时的 VHDX、图标及核对清单 |
| D 盘正式目录 | `D:\wsl_backup\alma-tm-lab` | 当前 `BasePath`，运行盘为 `ext4.vhdx` |

- **需要移动的只有发行版存储位置。** 项目仍在 `/home/sfmon/code/tm-lab`，Codex 仍通过 `remote-wsl:alma-tm-lab` 找到项目。使用同一注册项可以避免注销、同名重建和重新关联项目。本次未注销发行版，未手工修改注册表，也没有重建 Codex 项目。
- **挂载的 Windows 数据要单独核对。** 原 D 盘是移动硬盘。新 NVMe 继承了盘符，项目脚本中引用的 `/mnt/d/trademark-data` 在新盘上并不存在。此类数据不在 VHDX 内。运行图样导入前先核对旧盘实际盘符和数据位置。
- **按 Windows 文件大小估算空间。** 本次 VHDX 为 136.46 GiB，虚拟容量 700 GiB。冷备份和正式盘同时放在 D 盘约占 272.92 GiB，另留增长空间。D 盘可用空间从 931.37 GiB 降至 658.45 GiB。同盘冷备份可回退迁移操作，无法覆盖这块 NVMe 整盘损坏。

## 迁移前记录身份，停写并做冷备份

以下 PowerShell 示例使用注册发行版的 Windows 账户，在同一窗口分段执行。先替换实例名和路径，再逐段检查。遇到报错先停下，尤其不要在校验失败后继续移动。

```powershell
$name = 'alma-tm-lab'
$src  = 'C:\wsl_backup\alma-tm-lab'
$bak  = 'D:\wsl_backup\_rollback\alma-tm-lab'
$dst  = 'D:\wsl_backup\alma-tm-lab'
$lxss = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss'

wsl.exe --version
wsl.exe -l -v
$before = @(Get-ChildItem -LiteralPath $lxss -ErrorAction Stop |
    Get-ItemProperty | Where-Object DistributionName -eq $name)
if ($before.Count -ne 1 -or $before[0].BasePath -ne $src -or $before[0].Version -ne 2) {
    throw '先确认发行版名称、注册路径和 WSL 版本'
}
$before = $before[0]
$before | Format-List DistributionName,PSChildName,BasePath,VhdFileName,DefaultUid,Version
Get-ChildItem -LiteralPath $src -Force
Get-PSDrive C,D
```

1. 记录 `PSChildName`（发行版 GUID）、`BasePath`、VHDX 文件名、默认 UID、默认发行版，以及 Linux 用户、项目路径、Git HEAD 和工作区状态。另存 Codex 项目、主机和会话 ID 的对应关系。只核对必要字段，避免复制会话正文到排障记录。
2. 若正在运行，先停止写入任务、正常关闭实际运行的数据库，执行 `sync`，关闭可能自动重连的 IDE、Codex 和资源管理器 WSL 窗口。必要时执行 `wsl.exe --terminate $name`，再用 `wsl.exe -l -v` 确认 `Stopped`。本次备份前，五个发行版均已停止，未执行全局 `--shutdown`。
3. 确认虚拟磁盘已释放，再复制整个源目录。**复制完成并释放写入句柄后**，独立读取源盘和备份计算 SHA256。资源管理器可能预先分配完整文件大小，不能仅凭大小判定完成。

本次通过资源管理器复制了 `ext4.vhdx` 和 `shortcut.ico`。以下是等价的首次备份示例，**已有备份时不要覆盖**。本例要求源目录中的磁盘名为 `ext4.vhdx`。

```powershell
if ((Test-Path -LiteralPath $bak) -or (Test-Path -LiteralPath $dst)) {
    throw '备份或正式目录已存在，先确认用途'
}
New-Item -ItemType Directory -Path $bak -ErrorAction Stop | Out-Null
Get-ChildItem -LiteralPath $src -Force -ErrorAction Stop |
    Copy-Item -Destination $bak -Recurse -ErrorAction Stop
function Get-DistroDiskHash([string]$Dir) {
    (Get-FileHash -LiteralPath (Join-Path $Dir 'ext4.vhdx') -Algorithm SHA256 -ErrorAction Stop).Hash
}
$baseline = Get-DistroDiskHash $src
if ((Get-DistroDiskHash $bak) -ne $baseline) { throw '冷备份校验失败' }
$baseline
```

本次另外在冷备份目录保存了 `SHA256SUMS`、`wsl-registration.json`（注册关键字段）和 `codex-project.json`（项目关联及会话清单）。这些是额外生成的本地核对资料，不由 `--move` 自动生成。不要把清单、真实 GUID、会话 ID 或凭据提交到公共仓库。

## 更新 WSL 时遇到 403

旧版 `2.7.10.0` 已支持 `--move`。考虑到微软有过[跨盘移动时设置 VHD 所有者失败的修复](https://github.com/microsoft/WSL/discussions/40942)，本次在冷备份后先更新稳定版。其他机器可根据已安装的版本和已知问题决定是否升级。

```text
PS> wsl --update
Checking for updates.
Forbidden (403).
Error code: Wsl/UpdatePackage/0x80190193
```

**本次实测 GitHub 匿名 REST API 配额已耗尽。** [WSL 2.7.10 的版本查询代码](https://github.com/microsoft/WSL/blob/2.7.10/src/windows/common/wslutil.cpp#L778-L793)访问 GitHub 的最新发布接口。在本机浏览器打开[同一接口](https://api.github.com/repos/Microsoft/WSL/releases/latest)，响应明确包含 `API rate limit exceeded`。再查 `core`，得到 `limit=60`、`used=60`、`remaining=0`。本次返回的重置时间换算为北京时间 20:16:32。

在与更新进程使用**同一网络出口**的 Windows 环境检查。已登录的 `gh api` 使用另一套额度。如果不同工具的代理配置不同，先核对实际出口。

```powershell
curl.exe -sS -A wsl-install -D - -o NUL https://api.github.com/repos/Microsoft/WSL/releases/latest |
    Select-String '^(HTTP/|X-RateLimit-|Retry-After:)'
$core = (Invoke-RestMethod 'https://api.github.com/rate_limit').resources.core
$core | Select-Object limit,used,remaining,reset
[DateTimeOffset]::FromUnixTimeSeconds([long]$core.reset).ToLocalTime()
```

| 看到的证据 | 处理方式 |
| --- | --- |
| HTTP 403/429，`X-RateLimit-Remaining: 0` 或响应明确提示配额耗尽 | 按返回的重置时间等待。匿名配额按出口 IP 计算，共享代理可能共用 60 次/小时的额度。也可换到有额度的可用网络后重试。 |
| 403 但配额仍有剩余 | 看响应正文、`Retry-After`、代理和网关策略。只凭 403 不能断言是主配额耗尽。 |
| `wsl -l -v` 返回 `Wsl/E_ACCESSDENIED`，或读取本地注册表被拒绝 | 这是另一条排查路径。本次受限会话无权访问 WSL 服务，同一台机器上用户自己的 PowerShell 可以正常操作。 |

恢复后重新执行 `wsl.exe --update` 和 `wsl.exe --version`。本次成功升级到 `3.0.5.0`，内核从 `6.18.33.2-2` 升到 `6.18.58.1-1`。成功重试前是否切换了代理节点未核实，无法据此判断具体是谁用完了配额。

如果仍然失败，可在[微软 WSL 官方稳定版发布页](https://github.com/microsoft/WSL/releases/latest)选择匹配系统架构的 MSI。`--web-download` 仍可能查询相同接口，见 [WSL #40285](https://github.com/microsoft/WSL/issues/40285)。参考 [GitHub REST API 限流说明](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)。

## 移动正式盘并在首次启动前校验

更新后单独执行 `wsl.exe -l -v`，确认 `alma-tm-lab` 仍为 `Stopped`。暂不打开项目，避免 IDE 自动启动 WSL。下面的 `$dst` 是正式目录，不能填入 `_rollback` 下的路径。

```powershell
& {
    if (Test-Path -LiteralPath $dst -ErrorAction Stop) { throw '目标已存在，停止并检查' }
    if (!$baseline -or !$before.PSChildName) { throw '缺少迁移前基线' }
    if ((Get-DistroDiskHash $src) -ne $baseline -or (Get-DistroDiskHash $bak) -ne $baseline) {
        throw '源盘或备份已变化，先确认是否重新启动过'
    }
    # 本次对应 wsl.exe --manage alma-tm-lab --move "D:\wsl_backup\alma-tm-lab"
    wsl.exe --manage $name --move $dst
    if ($LASTEXITCODE -ne 0) { throw '迁移失败，保留现场并检查两侧文件和注册项' }

    $after = Get-ItemProperty -LiteralPath (Join-Path $lxss $before.PSChildName) -ErrorAction Stop
    $after | Format-List DistributionName,PSChildName,BasePath,VhdFileName,DefaultUid,Version
    if ($after.DistributionName -ne $name -or $after.BasePath -ne $dst -or
        $after.VhdFileName -ne 'ext4.vhdx' -or $after.Version -ne 2 -or
        $after.DefaultUid -ne $before.DefaultUid) { throw '注册信息偏离基线，先不要启动' }
    if ((Get-DistroDiskHash $dst) -ne $baseline) { throw '迁移后散列不一致，先不要启动' }
}
```

[WSL 3.0.5 的移动实现](https://github.com/microsoft/WSL/blob/3.0.5/src/windows/service/exe/LxssUserSession.cpp#L957-L1033)会检查运行状态、创建目标目录、移动 VHDX 并更新原注册项。本次 C 盘原目录仍有 `shortcut.ico`，只要核对注册路径和磁盘文件即可，勿为清空目录顺手删除图标。

本次分别核对了迁移前源盘、冷备份和首次启动前的正式盘。三者均为 **146,523,815,936 字节**，完整 SHA256 一致。原 GUID 可读，`BasePath` 指向 D 盘正式目录，`VhdFileName=ext4.vhdx`，默认发行版仍为 `alma-appops-hub`。

## 首次启动和验收

不指定 `-u`，才能验证正常登录时选中的用户。按项目调整路径后在 PowerShell 中执行：

```powershell
wsl.exe -d alma-tm-lab --cd /home/sfmon/code/tm-lab --exec /bin/bash -c 'id; echo HOME=$HOME; pwd; findmnt -n -o SOURCE,FSTYPE,OPTIONS /; df -h /; git --no-optional-locks status -sb; git rev-parse --short=12 HEAD; .venv/bin/python -B -V; test -r ~/.codex/state_5.sqlite && echo Codex-DB-readable; test -w . && echo Project-writable'
```

| 验收项 | 本次证据 |
| --- | --- |
| 默认用户 | 注册表 `DefaultUid=0` 与迁移前相同。`/etc/wsl.conf` 的 `[user]` 段下的 `default=sfmon` 生效，`id` 为 `1000:1000`，`HOME=/home/sfmon`。无需手改注册表。 |
| 文件系统 | 根分区为 ext4，挂载选项含 `rw`，`df -h /` 显示 688G、使用率 20%。D 盘正式 VHDX 写入时间更新，冷备份大小和修改时间不变，C 盘未重新出现 VHDX。不要依赖 `/dev/sdd` 这类动态设备名。 |
| 项目 | 目录可写，`main...origin/main`，无工作区变更，HEAD 与迁移前一致。虚拟环境为 Python 3.12.15。 |
| Codex | `~/.codex/state_5.sqlite` 可读。Windows 端原 Remote Project 的 ID、主机及 Linux 路径不变。比对迁移前保存的主会话 ID，项目和主机关联均为 46/46。 |
| 验收范围 | 冷备份中查到 46 个未归档主会话、107 个子会话和 1 个已归档主会话，共 154 份记录，含 `.jsonl.zst`。迁移后尚未在客户端实际接续历史对话，也未验证手机端、外部数据库或外接盘数据。 |

**复查 Codex 时**，在原项目里打开一条历史对话并验证能否接续。检查 Windows 侧 `.codex-global-state.sqlite` 中的 `remote-projects`、`thread-project-assignments` 和 `thread-project-membership-host-ids` 时，只读比对目标项目和会话 ID。离线读取 Linux 侧 SQLite 时要考虑已提交的 WAL 内容。文件名和内部字段随版本变化，不要直接编辑数据库修复关联。

## 失败处理和保留期限

- **移动失败或路径不一致**：停止重试，保留两侧文件和冷备份。依次确认原 GUID 的 `BasePath`、两侧 VHDX 是否存在及散列。不要执行 `wsl --unregister`，不要把冷备份直接当作运行盘。
- **迁移成功后需要退回 C 盘**：若当前实例可用，先保存新增数据、正常停写并确认 `Stopped`。确认 C 盘空间、目标目录和文件无冲突后，优先用同一 `--move` 机制移回最新正式盘。若运行盘损坏，用冷备份的副本恢复并评估备份时间点之后的数据差异。回退流程本次未实操。
- **本次留存建议**：至少保留至 2026-12-31，待项目使用、历史会话接续及所需外部依赖确认后再决定是否清理。没有安排自动删除。
