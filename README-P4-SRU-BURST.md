# P4can-UNLOCKER-plus（ESP32-P4）v3.35.3.10-sru — 0x331 20Hz Burst + 无限距离召唤

> 固件内 `FW_VERSION` 已改为 **`3.35.3.10-sru`**，OTA 成功后可在设备 `/api/system/stats` 或关于页确认。

基于你提供的 `P4can-universal-noreboot-plus-main` 源码修改。

## 1）0x331 免重启：20 Hz + Burst 注入

- 稳态补发从 10 Hz 改为 **20 Hz（50 ms）**；
- 窗口 60 秒、单窗口上限 **1200 帧**（60s × 20Hz）；
- 窗口内**持续 burst 注入**，不再因为车端原厂 0x331 新鲜而让路；
- 去掉「被封车辆（Banned Car）」前置条件，**只需开启「TLSSC 恢复」**；
- 保留原有的 `TLSSC 恢复` 开关、缓存（NVS）、唤醒/恢复重开窗、TX 屏障与管理员挂起保护；
- 页面提示同步改为「仅需 TLSSC 恢复」。

## 2）无限距离召唤（0x309 → 0x3DB）

移植自 Tesla-P4CAN-Ultra 的 `summon_range_unlock.h`：

- 从底盘 CAN 监听 `0x309`（车辆 GPS）与 `0x3DB`（手机坐标）；
- 收到原厂 `0x3DB` 后，将 **bits 0..56（lat 28 bit + lon 29 bit）** 替换为车辆坐标，
  保留 byte7 精度/标志位；不修改 `0x3DC` 目标点；
- 原厂 `0x3DB` 到达即补发，并在原厂帧 5 秒新鲜期内以 **10 Hz** 心跳补发；
- 5 秒没有原厂 `0x3DB` 自动停止（保留原厂松手即停安全机制）；
- Model Y L（Party + VH）不支持；
- 开关存 NVS `features/sruOn`，默认关闭；
- 页面路径：设置 → **无限距离召唤**（新增面板，含状态、坐标计数、心跳/跳过/失败、目标/原厂距离）；
- API：
  - `GET /api/summon-range/stats`
  - `POST /api/summon-range/update?enabled=1|0`

## 3）集成位置

| 文件 | 改动 |
|---|---|
| `summon_range_unlock.h` | 新增（从 Ultra 移植） |
| `service_settings.h` | 末尾 include 该头文件 |
| `P4can-universal-noreboot.ino` | setup 中调用 `sruLoad()` |
| `can_runtime.h` | CAN B / EXTRA 接收处 `sruObserve()`；服务循环 `sruTick()` |
| `web_api.h` | 新增 stats/update handler 与路由 |
| `zh-CN/dashboard_source.zh-CN.html` | 新增设置行、面板与轮询/开关 JS |
| `tlssc_norestart.h` | 20 Hz、1200 帧、持续 burst、去掉 banned 门控 |

## 4）编译信息

- 目标：ESP32-P4，**ChipVariant=postv3（REV3.X）**，Flash 16 MB，
  `app3M_fat9M_16MB`，`PSRAM=enabled`（QSPI），中文仪表盘；
- app **1,639,190 B / 3 MB（52%）**；全局变量 **150,320 B（45%）**。

## 5）刷机与使用

1. 推荐 **OTA**：P 挡连接设备热点 → `http://192.168.4.1` → 设置 → 固件更新 → 上传
   `P4can-UNLOCKER-plus-SRU-burst-v3.35.3.10-zhCN-16MB-OTA.bin`；
2. 重启后：
   - 设置 → 服务/TLSSC：打开「TLSSC 恢复」（不再需要 Banned）；
   - 设置 → **无限距离召唤**：打开开关；
   - 可查看 `/api/summon-range/stats` 的 `enabled/state/rx309/rx3db/modified/hb/txFail/stockM/goalM`；
3. 整片 `FULLFLASH...merged.bin` 从 0x0 刷会清空 NVS（包括所有开关）；
   仅在救砖/首次刷机时使用，之后重新打开上述开关。

## 6）注意

- 仅用于封闭场地/台架研究；无限距离召唤会让车机认为手机一直在车旁，
  必须全程人工监控，松手是否停仍由车机原厂逻辑决定；
- 0x331 20 Hz 连续 burst 期间会持续占用底盘 CAN 一帧/50 ms，直到 60 s 窗口结束；
- 未做实车/台架验证，先在安全环境测试；
- 本包是 **16 MB postv3 中文版**；若你的板是 32 MB 或 prev3（旧芯片），需按对应配置重新编译。

## 7）远程 OTA 前必须确认（1200 km 外无法 USB 救砖）

**这块 OTA 只适用于：ESP32-P4 REV3.X（postv3）+ 16 MB Flash + C6 协处理器 + 中文版。**

远程发送前请让客户确认 / 你核对：

1. 客户当前固件的 **OTA 文件名/版本**是否也是 C6 16MB REV3.X 系列；
2. 当前设备能否打开 **`http://192.168.4.1` 的固件更新页**（`/update` 路由存在）；
3. 客户车处于 **P 挡**、设备供电稳定（不要用易掉电的充电宝/点烟器），网络稳定；
4. 只能上传 **OTA 文件**（约 1.6 MB），**不要**上传 `FULLFLASH...merged.bin`；
5. 最好保留客户当前版本的同款 OTA 文件作为回滚备份；
6. 刷完让客户打开 `/api/system/stats`（或关于页），确认 `fwVersion` 为 **`3.35.3.10-sru`**；
7. 远程过程中必须保持 CAN 设备在线，客户不要同时操作车辆。

**如果客户板子是 C5、32 MB、prev3（REV1.X），或旧固件不是同一分区方案，请不要发这个 OTA**，让我按对应配置重新编译。

功能风险提示：OTA 会保留 NVS，所以客户之前若开着「TLSSC 恢复」，升级后重启就会立刻进入 20 Hz burst 60 s；「无限距离召唤」默认关闭，需客户在安全封闭场地手动打开。
