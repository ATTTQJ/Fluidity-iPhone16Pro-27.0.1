# Fluidity：iPhone 16 Pro / iOS 27.0.1 适配报告

## 状态与适用范围

- 设备：iPhone 16 Pro
- 机型标识：`iPhone17,1`（D93AP，A18 Pro）
- 系统：iOS 27.0.1
- 精确 Build：`24A446`
- XNU：`xnu-13432.2.10~2`
- v10 参数：`retry = 16`（最多尝试 16 次），`highwater = 2`（并发上限为 2），退避时间从 400 ms 起，最长 3 s。
- 状态：**静态推导 candidate；GitHub Intel 云编译已通过，尚未真机验证**
- 内核 SHA-256：`fa07057bf34f33af1ec26681ad0c87c13e5aaa548a300740eddb0e92876e5f95`

只会在 `hw.machine=iPhone17,1` 且 `kern.osversion=24A446` 时启用。其他机型、27.0、27.0 beta 或其他 Build 不会共用这张表。

> A18 Pro 的 HWX subtype 9 读取/清零载体目前由静态编译生成，上游明确标记为 hardware untested。地址推导正确不等于 ANE 一定接受载体；首次运行仍可能失败或触发内核 panic。不要把本补丁描述成已稳定支持的版本。

## 修改内容

1. `sources/krw/target_profile.m`
   - 新增 `iphone17,1-24A446` 的完整 KRWTargetProfile。
2. `Fluidity/remotecall/offsets_24a94425.h`
   - 新增精确的机型 + Build 检测。
   - 新增独立的 RemoteCall 偏移表，不从 arm64e.x1 或其他 SoC 继承未验证布局。
   - 当前代码不使用且未独立证明的字段保持为零。
3. `resources/read_s9_template.hwx`、`resources/zero_s9_template.hwx`
   - 新增 subtype 9 载体。
4. `Fluidity.xcodeproj/project.pbxproj`
   - 将两个新 HWX 文件加入 Resources build phase。
5. `sources/krw/krw.m`
   - 为旧 SDK 云编译增加固定 104 字（416 字节）、8 字节对齐的 `HOST_VM_INFO64` 目标缓冲区。
   - 两个调用点均使用目标 ABI，不依赖构建机 SDK 的较短结构体，也没有删除溢出保护。
6. `resources/kernelcache.iphone17,1-24A446`
   - 内置官方 IPSW 中提取的精确 IM4P，大小 23,406,343 字节，SHA-256 为 `b0a7f12c8e859c9706617b4cf84bbbd1b3dd66199b74eba5690ecf614dd8e6cb`。
   - 对应原始 fileset kernelcache 的 SHA-256 仍为 `fa07057bf34f33af1ec26681ad0c87c13e5aaa548a300740eddb0e92876e5f95`。
   - 真机首次 KASLR CACHE MISS 不再依赖 libgrabkernel2 在线下载。

## KRW / ANE 关键地址

| 字段 | 值 |
|---|---:|
| `staticKernelBase` | `0xfffffff00700c000` |
| `imageSize` | `0x4994000` |
| `textExecBase` | `0xfffffff00ab48000` |
| `textExecProbeSize` | `0x100000` |
| `traceRingBase` | `0xfffffff00b95ca80` |
| `traceRingCounter` | `0xfffffff00b974a80` |
| `scratchBase` / `scratchSize` | `0xfffffff00b971a80` / `0x3000` |
| `hostVMInfo64ControlBase` | `0xfffffff00b708128` |
| `hostVMInfo64DataBase` / size | `0xfffffff00b7f6030` / `0x1a0` |
| `bulkReadControlBase` | `0xfffffff00b708218` |
| `bulkReadDataBase` | `0xfffffff00b7f62cc` |
| `bulkReadFlavor` / count | `3` / `4` |
| `bulkReadAckControlBase` | `0xfffffff00b708150` |
| `bulkReadAckDataBase` | `0xfffffff00b7f61d0` |
| `bulkReadAckFlavor` / count | `5` / `12` |
| `readPostObjectLinkOffset` | `0x2710` |
| `readSinkLowPlane` / high | `237` / `238` |
| `writeLowPlane` / high | `93` / `94` |
| `exactBindVectorOffset` | `0x160` |
| `hwxCPUSubtype` | `9` |
| `zeroMapCount` | `1` |

HWX 模板：

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `read_s9_template.hwx` | 65536 | `87ded250e2962d0ca0831c8c9eb0a189481e6522b9f509feba7fcc4625a0ad91` |
| `write_max_template.hwx` | 81920 | `e42142a4703dc6f575eda8ce3b3044a77a4b35b51b22a731455c3585d188e280` |
| `write_exact6_template.hwx` | 81920 | `8c176a4379c7c7ad30558ba5452c3f1f573f7b3bb430ddff48ae14a08cc8b636` |
| `zero_s9_template.hwx` | 65536 | `9c04e4cff00cd8635cbf1cb25544193eb613a52d53461d7d3206fe166ff65cfe` |

已检查：`read_s9` 包含 237/238 平面，`zero_s9` 包含 105/106 平面；写模板会在加载时按现有逻辑从 subtype 7 重定向到 9。

## RemoteCall 偏移

| 字段 | 值 |
|---|---:|
| `base` | `0xfffffff00700c000` |
| `allproc` | `0xfffffff00b790280` |
| `pid_hash_descriptor` | `0xfffffff00b834308` |
| `proc_list_next` | `0x0` |
| `proc_name` | `0x56d` |
| `proc_pid` | `0x60` |
| `proc_task` | `0x768` |
| `proc_pid_hash_link` | `0xa0` |
| `proc_ro` | `0x18` |
| `proc_ro_task` | `0x8` |
| `proc_ro_ucred` | `0x30` |
| `task_map` | `0x28` |
| `task_itk_space` | `0x310` |
| `task_threads` | `0x50` |
| `task_exc_guard` | `0x614` |
| `task_shared_region_slide` | `0x644` |
| `thread_options` | `0xc8` |
| `thread_jop_pid` | `0x1d0` |
| `thread_rop_pid` | `0x1c8` |
| `thread_machine_flags` | `0x100` |
| `thread_machine_cpu_data` | `0x1b8` |
| `thread_machine_user_state` | `0x110` |
| `thread_machine_kstackptr` | `0x150` |
| `thread_ctid` | `0x4f0` |
| `thread_mach_exc_os_reason` | `0x3b8` |
| `thread_mach_exc_type` | `0x3bc` |
| `thread_mach_exc_code` | `0x3c0` |
| `thread_mach_exc_subcode` | `0x3c8` |
| `thread_mutex_lck_mtx_data` | `0x440` |
| `thread_ast` | `0x434` |
| `thread_t_tro` | `0x418` |
| `thread_task_threads` | `0x408` |
| `thread_ro_owner` | `0x18` |
| `thread_ro_task` | `0x28` |
| `thread_ro_exc_actions` | `0x30` |
| `cpu_active_thread` | `0x30` |
| `cpu_pending_ast` | `0x4c` |
| `arm_kernel_saved_state_sp` | `0x60` |
| `ipc_space_table` | `0x48` |
| `ipc_entry_object` | `0x0` |
| `ipc_entry_size` | `0x18` |
| `ipc_port_kobject` | `0x50` |

代码内另外保留了已推导但当前 RemoteCall 路径未使用的 `vm_map` / `pmap` 字段。报告中的 `base` / `proc_ro_task` 是推导记录；上游 `KRWDuoRemoteCallOffsets` 不含这两个字段，因此未把它们强行加入运行时分发表。其余未证明且未使用字段保持零，后续若新增访问代码，必须先从同一 kernelcache 推导，不能直接复用参考机型。

## 交叉验证证据

- 官方 IPSW 中只提取 `kernelcache.release.iphone17`，没有修改固件。
- `tools/target_profile.py` 与 `ios-offsets-db` 的静态内核地址一致。
- `OffsetFinder2/terminus_profile.py` 独立重算的完整 KRW 行与补丁一致。
- `pinsertchild` 确认 `allproc=0xfffffff00b790280`。
- 子进程创建路径在 `proc+0x768` 建立 task，确认 `proc_task=0x768`。
- PID 哈希插入和查找两条独立路径均确认链表节点为 `proc+0xa0`。
- `vm_shared_region_update_task` 直接读写 `task+0x644`，确认 shared-region slide。
- `thread_machine_user_state=0x110`、`thread_machine_flags=0x100` 与目标内核的 thread.machine 类型编码及布局探针一致。
- RemoteCall 当前源码实际消费的 33 个字段全部有目标值。
- `git diff --check` 通过；Xcode 工程中两个新资源均已登记。

## GitHub 云编译

仓库包含 `.github/workflows/build-ipa.yml`：

- Runner：`macos-26-intel`（x86_64）；本次实际使用 Xcode 26.6 / iPhoneOS 26.5 SDK。
- 目标仍是 `Release / generic iOS / arm64e`，不读取任何 Apple 证书或签名密钥。
- 构建后检查两个 subtype 9 HWX 文件确实进入 `.app`。
- Actions Artifact 名：`Fluidity-iPhone16Pro-27.0.1-unsigned`。
- 产物为未签名 IPA 和对应 SHA-256，保留 14 天；安装前仍需用你自己的侧载/签名工具处理。

在 GitHub 仓库的 Actions 页面选择 **Build Fluidity IPA → Run workflow** 即可手动编译。推送源码、资源或工作流的修改也会触发。

### H18 双映射 zero 载体修复（v4，当前推荐）

Run `52091243550` 真机后续日志证明：

- KASLR 内存在 2 GiB 上限下成功通过：`hold: 2048 MB ...`、`groom: 0.75s`、`KASLR slide 0x328c4000`、`kernel load address 0xfffffff0398d0000`，并写入 `krw-slide-cache.plist`（后续启动直接 `KASLR CACHE HIT`）。
- 新失败点是 `zero64 did not reach the pinned post-store failure: loaded=1 handle=... error=none`。原因：此前使用的是单映射 65536 字节 `zero_s9_template.hwx`，在当前 Build 上会成功加载而不是按预期在 store 后拒绝，导致自检不匹配。

修正来源：Terminus 上游 PR #36《Add iPhone17,1 / 24A446 target profile》（commit `01c5542c...`，标注真机 runtime-validated，使用 H17 读载体 + H18 双映射 zero 载体）。

- 换用 `resources/zero_s9_h18.hwx`（81920 字节，SHA-256 `f47201b1cd41ebaa054c83a67688a7b49670194b7fd34c2721673653a415dd6f`）。
- profile 增加 `KRWCapabilityTransientZeroWrite`、去掉 `KRWCapabilityNoTargetZero`，`zeroTemplate = "zero_s9_h18"`、`zeroMapCount = 2`。
- 旧的 `zero_s9_template.hwx` 仍随包保留以通过既有工作流校验，但 profile 不再引用它。
- 最新构建：Run `52091243550` 全部成功；IPA 25,637,493 字节，SHA-256 `899e230df9edf536978c1ce393688e0912080693c8013e97b898d32ebfa1447c`。
- 已复核：IPA 哈希、thin arm64e、`zero_s9_h18.hwx` 哈希、read_s9 哈希、内置 kernelcache 尺寸与哈希全部一致。

这是当前最新版本。若真机 `zero64` 通过，下一步会进入 `write64_max` / `EXACT_SCRATCH` / KRW conformance 与 RemoteCall 阶段；仍以真机新日志为准。

### 已完成的构建

- 最新 Actions Run：`52090248507`，全部步骤成功。
- 构建提交：`f5a7b182845136efcee01a47a8c0ed6728f85782`。
- IPA：`Fluidity-iPhone16Pro-27.0.1-unsigned.ipa`，25,631,847 字节。
- IPA SHA-256：`62fa2e0237002d73d69f46f144a54662052305c89c93e545c9c408a164e7306b`。
- 下载后复核：SHA-256 与 Artifact 校验文件一致；可执行文件是 thin Mach-O `arm64e`；两个 subtype 9 HWX 与内置 kernelcache 的哈希均一致；二进制中包含新的 `[*] hold:` 日志和 `kslide_hold_mb` 微调路径。
- 不包含 `embedded.mobileprovision`，因此它不是已签名、可直接安装的版本。

### 真机日志定位到的闪退原因

上一版（Run `52088531000`）在 iPhone 17,1 / 24A446 真机上的 `Fluidity.log`：

```text
TARGET iphone17,1-24A446
templates verified (read/write_max/write_exact/zero64) hwx_subtype=9
KASLR CACHE MISS
KASLR KERNELCACHE using bundled exact-build image path=.../Fluidity.app/kernelcache.iphone17,1-24A446
KASLR DISCLOSURE starting (profile=iphone17,1-24A446, timeout=60s)
KASLR DISCLOSURE [*] kernelcache ..., 873655 candidate return addresses
KASLR DISCLOSURE [1] LZFSE stream: ...
KASLR DISCLOSURE [2] .../lzfse_short_block.1579: ...
KASLR DISCLOSURE [*] tick source: getloadavg
KASLR DISCLOSURE [*] memory: 7645 MB RAM, 6540 MB available to this app before jetsam
```

日志证明：机型/Build 匹配、HWX subtype 9 校验、内置 kernelcache 加载、LZFSE 载体创建、时间源与栈停放全部成功。失败发生在 `memory:` 行之后、`squeeze()`（内存压力 groom）尚未打印 `groom:` 之前。

该 8 GiB 机型上 `os_proc_available_memory()` 报约 6.5 GiB 余量；旧逻辑会分配约 6 GiB 来贴近 jetsam 上限，导致 App 在进入 KASLR 页扫描前被系统 jetsam 终止（表现即转圈后闪退）。这与上游 Fluidity PR #1 及 Terminus PR #34 记录的 8 GiB 设备问题一致。

修复位于 `sources/kaslr/kaslr_slide.c`（移植上游同一方案）：

- `SQ_APP_MARGIN` 从 384 MiB 调整为 640 MiB。
- 新增 `SQ_HOLD_MAX = 2 GiB`，内存占用预算被限制在 2 GiB。
- `sustain_thread` 每轮只触碰 4 个 16 MiB 块，间隔 20 ms，避免拖垮内存压缩器。
- 新增 `Documents/kslide_hold_mb`（256–4096）可在真机上微调占用，无需重编。
- 启动日志会新增 `[*] hold: X MB of Y MB budget (available Z MB)`。

新版首次运行预期日志会继续出现 `[*] hold:`、`[*] groom:` 以及逐秒的扫描进度；若在 `hold:` 后仍闪退，可把 `Documents/kslide_hold_mb` 示例值试为 `1024` 或 `1536`，并把新的 `Fluidity.log` 或 `JetsamEvent`/`.ips` 发来。

## 本地构建与首次验证

需要 macOS 和 Xcode（原工程使用 Xcode 27.2 配置），Windows/Linux 无法完成 UIKit/IOKit iOS 构建与签名。

1. 在 macOS 打开 `Fluidity.xcodeproj`，选择自己的开发团队并设置唯一 Bundle ID。
2. 连接目标 iPhone 16 Pro，确认真机显示为 27.0.1（24A446）。
3. 先保留 Debug 日志，构建并安装。
4. 首次只验证 Terminus/KRW 初始化和载体准入；在 KRW 读写与 RemoteCall `getpid` roundtrip 通过前，不要继续动画或长循环。
5. 若出现 ANE error 59 / `bad program image`，立即停止。该错误可能需要 `h17` / `h17g` compiler-clone transport；本补丁没有加入该传输路径，不能靠改偏移解决。
6. 若出现地址校验失败、panic 或异常重启，不要重复运行。保留完整日志，并先重新核对 Build 和 kernel 哈希。

## 来源

- Terminus：https://github.com/Revealer-team/Terminus
- Fluidity：https://github.com/RomashkaTea/Fluidity
- iOS offsets DB：https://github.com/Ping-2o/ios-offsets-db
- OffsetFinder2：https://github.com/c22dev/OffsetFinder2
- 官方固件：https://updates.cdn-apple.com/2026FallFCS/59ffd938-75b6-41e5-af04-f4295ee8aeb3/iPhone17,1_27.0.1_24A446_Restore.ipsw
