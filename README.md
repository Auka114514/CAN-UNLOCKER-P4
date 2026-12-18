# CAN UNLOCKER · ESP32-P4（P4can-UNLOCKER-plus）

ESP32-P4 三路 CAN 车辆增强固件 · 中文版。

> 仅用于封闭场地研究与台架测试，请遵守当地法律与车辆保修条款。无限距离召唤会让车辆在无人近距离观察的情况下移动，必须全程人工监控；松手停车仍取决于车机原厂逻辑。

## 全部固件总览

本仓库归档目前已完成并交付的 ESP32-P4 固件：早期 16 MB P4+C6 基础适配版（中文、英文），自定义 SRU 实验线 `sru`（首版，后称 sru1）至 `sru10`，以及客户已验证的 cap1 基线。完整校验值见 `SHA256SUMS.txt`（共 37 个 `.bin` / `.zip` 文件）。

| 系列 / 版本 | OTA | 16 MB 整片镜像 | 源码 | 说明 |
|---|---|---|---|---|
| 早期 16 MB P4+C6 基础版 · 中文 | [OTA](P4can-universal-noreboot.C6.zh-CN.OTA.16MB.REV3.X.bin) | [FULLFLASH](P4can-universal-noreboot.C6.zh-CN.FULLFLASH.16MB.REV3.X.merged.bin) | [完整工程（含中英文）](P4can-universal-noreboot-C6-16MB.zip) | [说明](README-P4-16MB-C6.md) |
| 早期 16 MB P4+C6 基础版 · 英文 | [OTA](P4can-universal-noreboot.C6.en.OTA.16MB.REV3.X.bin) | [FULLFLASH](P4can-universal-noreboot.C6.en.FULLFLASH.16MB.REV3.X.merged.bin) | [完整工程（含中英文）](P4can-universal-noreboot-C6-16MB.zip) | [说明](README-P4-16MB-C6.md) |
| `sru`（首版，sru1） | [OTA](P4can-UNLOCKER-plus-SRU-burst-v3.35.3.10-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-SRU-burst-v3.35.3.10-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-SRU-burst-v3.35.3.10-source.zip) | [说明](README-P4-SRU-BURST.md) |
| `sru2` | [OTA](P4can-UNLOCKER-plus-SRU-burst-v3.35.3.10-sru2-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-SRU-burst-v3.35.3.10-sru2-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-SRU-burst-v3.35.3.10-sru2-source.zip) | [说明](README-P4-sru2.md) |
| `sru3` | [OTA](P4can-UNLOCKER-plus-v3.35.3.10-sru3-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-v3.35.3.10-sru3-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-v3.35.3.10-sru3-source.zip) | [说明](README-P4-sru3.md) |
| `sru4` | [OTA](P4can-UNLOCKER-plus-v3.35.3.10-sru4-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-v3.35.3.10-sru4-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-v3.35.3.10-sru4-source.zip) | [说明](README-P4-sru4.md) |
| `sru5` | [OTA](P4can-UNLOCKER-plus-v3.35.3.10-sru5-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-v3.35.3.10-sru5-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-v3.35.3.10-sru5-source.zip) | [说明](README-P4-sru5.md) |
| `sru6` | [OTA](P4can-UNLOCKER-plus-v3.35.3.10-sru6-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-v3.35.3.10-sru6-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-v3.35.3.10-sru6-source.zip) | [说明](README-P4-sru6.md) |
| `sru7` | [OTA](P4can-UNLOCKER-plus-v3.35.3.10-sru7-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-v3.35.3.10-sru7-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-v3.35.3.10-sru7-source.zip) | [说明](README-P4-sru7.md) |
| `sru8` | [OTA](P4can-UNLOCKER-plus-v3.35.3.10-sru8-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-v3.35.3.10-sru8-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-v3.35.3.10-sru8-source.zip) | [说明](README-P4-sru8.md) |
| `sru9` | [OTA](P4can-UNLOCKER-plus-v3.35.3.10-sru9-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-v3.35.3.10-sru9-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-v3.35.3.10-sru9-source.zip) | [说明](README-P4-sru9.md) |
| `sru10`（最新实验版） | [OTA](P4can-UNLOCKER-plus-v3.35.3.10-sru10-zhCN-16MB-OTA.bin) | [FULLFLASH](P4can-UNLOCKER-plus-v3.35.3.10-sru10-zhCN-16MB-FULLFLASH-REV3.X.merged.bin) | [源码 ZIP](P4can-UNLOCKER-plus-v3.35.3.10-sru10-source.zip) | [说明](README-P4-sru10.md) |
| `cap1` 客户验证基线（baicyber 官方） | [OTA](P4can-No-Reboot-v3.29.3-cap1-rev3-16m-ota.bin) | [完整镜像](P4can-No-Reboot-v3.29.3-cap1-rev3-16m-full.bin) | 无公开源码 | [说明](README-cap1-seat-baseline.md) |

> `sru5` 当时的交付目录只包含 OTA；本次归档从其同一次构建的产物中补入 16 MB 整片镜像，并计入校验值。早期 16 MB 基础版与 `sru1`–`sru5` 是历史版本；客户全功能优先用 `cap1`，自定义实验线的最新版是 `sru10`。

## 客户已验证全功能可用（推荐给客户）：baicyber 官方 v3.29.3-cap1

客户整片刷入 **baicyber 官方 `v3.29.3-cap1`（REV3 · 16MB full）** 后实测：

- **前排座椅调节 / 记忆可用**（主驾、副驾）
- **灯光功能可用**（AP 手动远光、远光爆闪、后雾灯爆闪、动态刹车灯等）

文件已归档在本仓库：

- `P4can-No-Reboot-v3.29.3-cap1-rev3-16m-full.bin` — 客户用的整片镜像，SHA256 `0FF015826AC43A07FF37B82714A0225F0777BD738546C28F3B0604C28BD741DF`
- `P4can-No-Reboot-v3.29.3-cap1-rev3-16m-ota.bin` — SHA256 `C9A21550AE1BACC77E9BC1BA017E3D51CFDBD7F643BA9F26823BB0807EF7EBEA`
- `README-cap1-seat-baseline.md` — 说明、注意事项与来源
- `SHA256SUMS-cap1.txt`

> **兼容性现状（重要）**：`v3.29.3-cap1` 属于 baicyber/P4can-No-Reboot 这条 P4 固件线；它带完整前排座椅和灯光，但**不包含**自定义 SRU 系列的 20Hz TLSSC / USB 清理 / 无限召唤多路诊断等修复。其 `seat_control.h`（以及新版灯光运行层）**没有公开源码**，所以目前无法从源码把两者合并成一个包；如果客户要座椅+灯光全功能，优先用本 cap1 基线。

## 我们的自定义实验版：v3.35.3.10-sru10

当前自定义版 **`3.35.3.10-sru10`**，基于另一条 P4can-universal 源码线：

- 包含 sru6 的 TLSSC 20Hz / USB 失败清理 / 无限召唤三路修复，sru7 的座椅请求来源位 / 有符号位置修复，sru8 的主驾座椅手动控制，sru9 的主驾记忆位 / 回位，以及 sru10 的主驾座椅前端 UI；
- 只有旧的副驾座椅记忆和旧灯光模块，**没有** cap1 的完整前排座椅控制和整套新灯光功能。

### 最新版 sru10（主驾座椅前端 UI）

- 中文 P4 座椅页面新增「主驾座椅（手动 + 记忆位）」区：当前四轴、两档已存位、TX/让行统计、保存/回位按钮、8 个按住方向键。
- 主驾按钮带 `side=left` 调用 sru9 的 API：保存/回位用 `dunocc/docc`、左侧闭环 + source=1；方向键用 `manual_start/manual_stop` + 左侧位。
- 副驾区域不变；`cancel` 停两侧。前端仅改中文仪表盘，并用 `tools/build_dashboard.py` 重新嵌入 `index_html.h`。
- 主驾仍不做自动占位 / 自动回位；未实车验证。
- 内存/全局变量：app **1,645,674 B（52%）**，全局变量 **150,496 B（45%）**。

### 上一版 sru9（主驾记忆位 / 回位）

- `save_unoccupied / save_occupied` 支持 `side=left`：保存 `0x4E2` 的 `driverPos`，写入 NVS `seatmem/dunocc`、`seatmem/docc`。
- `recall_unoccupied / recall_occupied` 支持 `side=left`：`seatClosedLoopMaskLeftPure` + source=1 的左侧闭环，50 ms 步进、500 tick（25 s）上限；到点发零请求并标记 reached。
- `/api/seat/stats` 新增 `driverUnoccupiedSlot`、`driverOccupiedSlot`。
- 副驾自动触发在 `driverAction != IDLE` 时暂停，避免两侧争用同一 0x4F3。
- 注意：主驾没有自动占位触发 / 自动回位，P4 前端 Seat 面板也还没加主驾按钮（走 API）；未实车验证。
- 内存/全局变量：app **1,644,832 B（52%）**，全局变量 **150,496 B（45%）**。

### 上一版 sru8（主驾座椅手动控制）

- 新增读取 `0x4E2` VCLEFT_seatStatus page 5（12-bit signed），`/api/seat/stats` 新增 `driverCurrent` / `driverPosFresh` / `driverAction` / `driverTxOk` / `driverTxFail` / `driverYieldCount`。
- 新增主驾手动按住移动：`POST /api/seat/action?action=manual_start&side=left&mask=0x...`，停止用 `manual_stop&side=left`；`side` 省略时默认 `right`，`cancel` 停两侧。
- 左侧位：`0x4,0x8`（前后）、`0x40,0x80`（靠背）、`0x400,0x800`（坐垫角度）、`0x4000,0x8000`（升降）；`0x4F3` source=1。
- 主驾实体开关 `0x3C2` page0 bits8..22 值=2 会让位；外部非零 0x4F3 也会让位。
- 注意：主驾目前只有手动移动，还没做主驾记忆位 / 前端按钮；未实车验证。
- 内存/全局变量：app **1,643,588 B（52%）**，全局变量 **150,496 B（45%）**。

### 上一版 sru7（副驾座椅请求来源位 + 有符号位置修复）

- 旧代码组 `0x4F3`（UI_frontSeatRequests）时保留模板 byte3，来源位为 0（INACTIVE）；按 Tesla 2026.26.6.5 信号库，`UI_seatAdjustmentSource` 位于 bit 24..26，必须显式写 1（主驾）/ 2（副驾）。
- sru7 给旧的副驾记忆 / 微调 / 回位请求统一写 source=2（BOTTOM_BAR_PASSENGER），帧长固定 4 字节；保留 byte3 高 5 位。
- `0x4E3` page-5 Track / Back / Lift / Tilt 是 12-bit 有符号，解码改为符号扩展；已存槽位兼容旧 raw-12-bit 与新 int16 编码。
- 注意：这仍只修复旧的副驾记忆模块，不等于 cap1 的完整前排座椅控制 / 记忆；未实车验证。
- 内存/全局变量：app **1,641,736 B（52%）**，全局变量 **150,432 B（45%）**。

### 上一版 sru6：心跳 epoch 修复

**修复 `summon_range_unlock.h::sruTick()` 持锁后重复获取 `canTxEpochSnapshot()` 导致 epoch 恒为 0、10 Hz 心跳永远不发送的问题。**

- 在已持有 `canTxBarrierMutex` 时直接读取 `canTxBarrierState.epoch`；
- 内存/全局变量占用：app **1,641,646 B（52%）**，全局变量 **150,432 B（45%）**（编译日志见 `port/compile-p4plus6.log`）；
- OTA 文件、整片镜像、源码与 SHA256 见下。

### 更早的 SRU 实验版（sru1–sru5）

`sru`（首版，索引中简称 sru1）至 sru5 是这条自定义实验线的历史迭代。对应 OTA、整片、全量源码、变更说明与 SHA256 校验值均已归档，文件链接见上方「全部固件总览」。这些早期版本仅用于保留演进记录和问题回溯，不代表当前推荐版本。

## 主要功能和修复

### 无限距离召唤（0x309 → 0x3DB）

- 车辆 GPS `0x309` 只在 **CHASSIS** 上接受；BODY 上同 ID 的 `ID309DAS_object` 不能覆盖车辆坐标；
- 手机坐标 `0x3DB`、目标点 `0x3DC` 接受 **BODY / CHASSIS / PARTY**，收到后**按原总线回发**补发帧；
- 原厂 `0x3DB` 每帧到达立即回发，原厂帧 5 秒新鲜期内以 10 Hz 心跳补发，5 秒无原厂帧自动停止；
- 开关 NVS：`features/sruOn`，默认关闭；页面：设置 → 无限距离召唤；
- API：`GET /api/summon-range/stats`、`POST /api/summon-range/update?enabled=1|0`；
- Model Y L 不支持；
- `/api/summon-range/stats` 含每路诊断：`rx309B/C/P`、`rx3dbB/C/P`、`rx3dcB/C/P`，以及 `raw309B/C/P`、`raw3dbB/C/P`、`raw3dcB/C/P` 原始 hex。
- 原厂 `0x3DB` 约 10 Hz 时，每帧都会立即回发，`hb` 可能一直为 0；看 `modified` 增长即可（P4 sru5 实车数据确认过）。

### TLSSC 0x331 免重启：20 Hz 持续 Burst

- 20 Hz（50 ms）补发，60 秒窗口，每窗口最多 1200 帧；
- 窗口内持续 burst；只需开启「TLSSC 恢复」，不再要求先开 Banned Car；
- 保留缓存、唤醒重开窗、TX 屏障与管理员挂起保护。

### USB 日志模式 / 发送门控（sru3）

- USB 模式切换失败会回滚 `passive`、清 transition、重算 adminHold；supervisor 8 秒硬超时；
- `GET /api/usb-mode/stats`、`GET /api/usb-mode/normal`、`GET|POST /api/usb-mode/set?passive=0|1`；
- 若处于 PASSIVE，所有 BODY TX 和无限召唤补发都会被禁止；这是“多个功能一起失效”的总门控。

### 灯光（sru2）

- `0x249` 有拨杆车型的远光爆闪和释放帧条件为 `stalkFresh`（模板新鲜即可），不再被车端回显的 PULL 卡住释放帧。

### 其他模块

- 三路 CAN：BODY（MCP2515）、CHASSIS、PARTY；
- 灯光/爆闪、后雾灯、Show Mode、SmartShift、副驾座椅记忆、FSD 设置、预加热、自动变道等原有功能保留；
- 中文仪表盘与 Android 配套 App 源码在源码包的 `android-app/`。

## 版本记录

| 版本 | 主要内容 |
|---|---|
| 16 MB P4+C6 基础版 `3.35.3.10` | 早期 16 MB P4+C6 适配，中英文双语；早于 SRU 实验线 |
| `3.35.3.10-sru10` | 中文前端主驾 Seat 区：当前位置 / 记忆按钮 / 方向键；保留 sru9 |
| `3.35.3.10-sru9` | 主驾记忆位 dunocc/docc + 左侧闭环回位；保留 sru8 |
| `3.35.3.10-sru8` | 0x4E2 主驾位置 + 0x4F3 左侧位手动控制（source=1）；保留 sru7 |
| `3.35.3.10-sru7` | 0x4F3 写 source=2（副驾）；0x4E3 page5 有符号 12-bit 解码；保留 sru6 |
| `3.35.3.10-sru6` | 修复 `sruTick()` 心跳 epoch；保留 sru5 全部内容 |
| `sru5` | 0x309 仅 CHASSIS；0x3DB/0x3DC 三路接收并同路回发；每路原始坐标诊断 |
| `sru4` | BODY 接收路径补上 `sruObserve()` |
| `sru3` | USB 模式失败清理真正接入；8 秒超时；`/api/usb-mode/*` 诊断/恢复 |
| `sru2` | 无限召唤支持 BODY/CHASSIS；0x249 爆闪释放用 `stalkFresh` |
| `sru` | TLSSC 20 Hz 持续 Burst；无限距离召唤移植 |

## 文件

以下为最新版及近期版本明细；全部版本（含早期 16 MB 与 sru1–sru5）的链接见上方「全部固件总览」。

- `P4can-UNLOCKER-plus-v3.35.3.10-sru10-zhCN-16MB-OTA.bin` — **最新实验版 OTA**（约 1.64 MB）
- `P4can-UNLOCKER-plus-v3.35.3.10-sru10-zhCN-16MB-FULLFLASH-REV3.X.merged.bin` — 16 MB 整片镜像（仅救砖）
- `P4can-UNLOCKER-plus-v3.35.3.10-sru10-source.zip` — sru10 全量源码
- `README-P4-sru10.md` — sru10 变更说明
- `P4can-UNLOCKER-plus-v3.35.3.10-sru9-zhCN-16MB-OTA.bin` — 上一版 OTA
- `P4can-UNLOCKER-plus-v3.35.3.10-sru9-zhCN-16MB-FULLFLASH-REV3.X.merged.bin` — 16 MB 整片镜像（仅救砖）
- `P4can-UNLOCKER-plus-v3.35.3.10-sru9-source.zip` — sru9 全量源码
- `README-P4-sru9.md` — sru9 变更说明
- `P4can-UNLOCKER-plus-v3.35.3.10-sru8-zhCN-16MB-OTA.bin` — 上一版 OTA
- `P4can-UNLOCKER-plus-v3.35.3.10-sru8-zhCN-16MB-FULLFLASH-REV3.X.merged.bin` — 16 MB 整片镜像（仅救砖）
- `P4can-UNLOCKER-plus-v3.35.3.10-sru8-source.zip` — sru8 全量源码（不含 `Final-Build` 二进制）
- `README-P4-sru8.md` — sru8 变更说明
- `P4can-UNLOCKER-plus-v3.35.3.10-sru7-zhCN-16MB-OTA.bin` — 上一版 OTA（约 1.64 MB）
- `P4can-UNLOCKER-plus-v3.35.3.10-sru7-zhCN-16MB-FULLFLASH-REV3.X.merged.bin` — 16 MB 整片镜像（从 0x0 烧录，会清空 NVS，仅救砖/首次刷机用）
- `P4can-UNLOCKER-plus-v3.35.3.10-sru7-source.zip` — sru7 全量源码（不含 `Final-Build` 二进制）
- `README-P4-sru7.md` — sru7 变更说明
- `P4can-UNLOCKER-plus-v3.35.3.10-sru6-zhCN-16MB-OTA.bin` / `-FULLFLASH...merged.bin` / `-source.zip` — 上一版 sru6 保留
- `README-P4-sru6.md` — sru6 变更说明
- `P4can-No-Reboot-v3.29.3-cap1-rev3-16m-full.bin` / `-ota.bin` — 座椅/灯光可用基线（baicyber 官方 v3.29.3-cap1，客户实测座椅控制与灯光均可用）
- `README-cap1-seat-baseline.md` — cap1 基线说明与哈希（座椅 + 灯光）
- `SHA256SUMS.txt` — 全部归档固件的合并校验值（37 项，含早期 16 MB 与 sru1–sru10）

SHA256：

- sru10 OTA：`7B5303E47672AFBE3343757F4035EBC68F2423F725F7298909D0F4AD07B9980D`
- sru10 FULLFLASH：`E75438A4F3371FEEECBD3A0CD9276A7CE56F7849704EB8FBF35A39EB81671915`
- sru10 源码：`CE5EEA43137DCDF8F0C760A615729FC542E850FE7A528281164EB0FD759318F1`
- sru9 OTA：`F72AB0FEE7EF18499EFB1A3339655674BCABB508AC29BE6722288D94219A9C30`
- sru9 FULLFLASH：`D7A60076A21C1E97BB1012487A6AFB0493C0D5EE3A97E927013918F91E72354D`
- sru9 源码：`580C1CD15D94DE74B2D2927B9427F90FD844FFEDE67FBE90D1B737E9C6B4476E`
- sru8 OTA：`011DCABE9223B3D5AD4DC5582E9FB181C1A0FE9FC87B2B1D043F372E7DD7ABF8`
- sru8 FULLFLASH：`F34638ACC295D1F9FF985FC80DCB9B4A5EE5F645DEEE84BABB265F5B77DDC231`
- sru8 源码：`8AA9C320349B14E2CEBFC312A2699BE99DE53D672274C6A158835F658CA1A4DB`
- sru7 OTA：`4E55A53E2C1CD5CEE422EACC93475C79B0807542285978BF6F64D1CE6E63C409`
- sru7 FULLFLASH：`82CE686B60B01AA0C71BFC73F0944EF1DBC69711707BE3868CF011789669DDB4`
- sru7 源码：`8997AEDE34B5FC9C25BA3D889DEC656E8CD24ED5CA3D93DC6998FF840F8A4603`
- sru6 OTA / FULL / 源码：`AB19E04224E925492B97545A31BF5D057E3986644DB858644360DB35FFA1ADB1` / `8DAA2BCD02DD0D7AD4D71B0DE9009A30C72DDAB474ECC914334C31BA3759B88C` / `D3E74F99E0402487050094FF83012382B8DE23E4ED9B3360A2505F9ACB74DA79`

## 刷机与验证

1. 推荐 OTA：连设备热点 → `http://192.168.4.1/update` → 上传最新 `...sru10...16MB-OTA.bin`；OTA 保留 NVS 和配置。
2. 重启后打开 `/api/system/stats` 或关于页，确认固件版本为 **`3.35.3.10-sru10`**。
3. 检查 `/api/usb-mode/stats`：`passive:false`、`adminHold:false`、`allRunning:true`、`onlineMask:15`、`extraFresh:true`；若 `passive:true` 可请求 `/api/usb-mode/normal`。
4. 确认车型/配置正确（此前用户车辆为 **Model Y Legacy**）。
5. 设置 → 无限距离召唤 → 打开开关，再看 `/api/summon-range/stats`：
   - `enabled:true`、`state:active`；
   - `rx3dbB` 或 `rx3dbC`（或 P）有增长；
   - `modified` 增长、`txFail` 接近 0；
   - `stockM` / `goalM` 不应是 99999（若为 99999，把 `raw309B/C/P`、`raw3dbB/C/P` 发回排查）。
6. 检查灯光/座椅：`/api/lighting/stats`、`/api/seat/stats`。

FULLFLASH 只在救砖或首次刷机时用；刷完会清空车型、座椅位置、灯光权限和召唤开关，需重新设置。**不要把 FULLFLASH 当 OTA 包。**

## 构建信息

- 芯片：ESP32-P4 **REV3.X（postv3）**，16 MB Flash，C6 协处理器，中文界面；
- FQBN：`esp32:esp32:esp32p4:ChipVariant=postv3,FlashSize=16M,PartitionScheme=app3M_fat9M_16MB,PSRAM=enabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio`；
- Arduino-ESP32 3.3.12；sru10 编译：app 1,645,674 B（52%），全局变量 150,496 B（45%）（详见 `README-P4-sru10.md`）；
- 源码归档：`P4can-UNLOCKER-plus-v3.35.3.10-sru10-source.zip`（根目录 `P4can-universal-noreboot/`）。

## 来源与声明

- 基于 P4can-universal-noreboot 项目及此前的 0x331/无限召唤移植修改；无限召唤算法参考 Tesla-P4CAN-Ultra 思路。
- 本仓库为私人仓库；未经授权请勿分发固件或源码。
- 尚未实车验证；所有 CAN 注入功能都可能影响车辆安全，作者不对使用后果负责。
