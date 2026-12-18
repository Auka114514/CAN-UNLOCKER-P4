# P4can-UNLOCKER-plus v3.35.3.10-sru2（ESP32-P4）— 修复座椅/召唤/爆闪终止

固件内版本号：`3.35.3.10-sru2`（OTA 后可在 `/api/system/stats` 或关于页确认）。
目标：ESP32-P4 REV3.X + 16 MB + C6，中文版。

## 先查一个最可能的共同原因：USB 日志模式 = PASSIVE

P4can 的 `PASSIVE`（只听模式）会禁止**所有 CAN 发送**。如果设备处于 PASSIVE，会出现：

- 无限距离召唤：`0x3DB` 补发根本发不出去，车机仍显示 15 m；
- 副驾座椅记忆：保存位置可能还在，但「移到无人/有人位」发送被禁止，表现为不可用；
- 远光爆闪：之前已点亮的爆闪，其「释放帧」发不出去，所以关不上。

请先看设备当前模式（`/api/system/stats` 里 `canEnter` 字段为 false 时基本就是被 hold/PASSIVE）：

- 若处于 PASSIVE，请在设置中切回 **NORMAL**；
- 旧版 P4can 的 USB 模式切换失败会留下 `canTasksStopping / canUsbTransitionHeld / canTxAdministrativeHold`
  卡死状态——**sru2 已修复**（见下）。

## sru2 修复内容

1. **USB 日志模式切换失败清理**（从 S3 版移植）：
   - 新增 `canUsbFinishMode(bool ok)`：失败时恢复切换前模式、清 `canUsbTransitionHeld`、
     复位 `canTasksStopping / canTaskNativeAQuiesced / canTaskTwaiQuiesced`、重算 `canTxAdministrativeHold`；
   - 所有失败路径统一清理；
   - supervisor 增加 8 秒硬超时，避免永久禁止发送。
2. **无限距离召唤**：
   - 原先只接受 `P4_CHASSIS` 上的 `0x309/0x3DB/0x3DC`；
   - 现在 **BODY 与 CHASSIS 都接受**（仍只处理标准 11-bit 数据帧），按收到帧的总线原路回发。
3. **远光爆闪关闭**：
   - 0x249 爆闪/释放分支原条件 `stalkReady`（要求拨杆处于 idle）在收到车端 pull 回显时会卡住；
   - 改为 `stalkFresh`，只要 0x249 模板新鲜就允许发爆闪帧和 **释放帧**，避免关不上。

## 使用与核对

1. OTA 上传 `...sru2-zhCN-16MB-OTA.bin`，重启；
2. 设置 → USB 日志/捕获模式：确认是 **NORMAL**（不是 PASSIVE）；
3. 无限距离召唤：打开开关，查看 `/api/summon-range/stats`：
   - `rx309/rx3db` 增长，`modified/hb` 增长，`txFail` 接近 0；
   - `carValid/stockValid` 应 true，`stockM/goalM` 有距离数值；
4. 座椅记忆：查看 `/api/seat/stats`：
   - `txSupported:true`、`posFresh:true`（收到 0x4E3）、`tmplFresh:true`（收到 0x4F3）；
   - 先「设为无人位置」「设为有人位置」，再「移至…」；
   - 如果 `posFresh`/`tmplFresh` 为 false，说明车身 BODY 帧没收到，不是按钮问题；
5. 远光爆闪：打开后再关闭，应发送 0x249 释放帧；`/api/lighting/stats` 中 `txOk` 增长、`strobeActive` 为 false。

## 仍然需要你确认的数据

如果 sru2 后还有问题，请发 P4 设备的：

- `/api/seat/stats`
- `/api/summon-range/stats`
- `/api/lighting/stats`
- 车辆配置（Model 3 Highland 无拨杆 / 有拨杆，P4can 里选的 profile）

另外：P4can 这版 lighting 只支持有拨杆的 0x249 爆闪；如果你这台是 Model 3 Highland（无拨杆），
远光爆闪按钮在 UI 里会被禁用，需要把 S3 版的 0x3C2 无拨杆爆闪逻辑再移植过来。

## 构建信息

- app 1,639,196 B / 3 MB（52%），全局变量 150,320 B（45%）。
