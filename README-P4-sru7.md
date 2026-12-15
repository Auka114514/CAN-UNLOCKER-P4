# P4can v3.35.3.10-sru7：座椅请求「来源位」+ 有符号位置修复

固件版本号：`3.35.3.10-sru7`。
这是 sru6 的增量更新，适用于 REV3.X · 16MB，OTA 包从 sru6 升级。

## 修复

- 旧 `seat_memory` 组 `0x4F3`（UI_frontSeatRequests）时保留模板 byte3，来源位通常为 0（INACTIVE）；按 Tesla 2026.26.6.5 信号库，`UI_seatAdjustmentSource` 位于 bit 24..26，必须显式写 1（主驾）、2（副驾）。
- sru7 给旧的副驾记忆 / 微调 / 回位请求统一写 source=2（BOTTOM_BAR_PASSENGER），帧长度固定 4 字节，byte3 高 5 位保留。
- `0x4E3` page-5 的 Track / Back / Lift / Tilt 为 12-bit 有符号字段；解码现在做符号扩展。旧代码把负位置当 4000+ 的正数，闭环可能朝反方向走。已存槽位兼容旧 raw-12-bit 与新 int16 两种编码。
- 其余 sru6 行为不变：TLSSC 20Hz、USB 模式失败清理、无限召唤三路（0x309 仅 CHASSIS / 0x3DB/0x3DC 三路接受并同路回发）。

## 重要说明

- 这个修复只针对旧的**副驾座椅记忆 / 手动微调**模块；它不等于 cap1 的完整前排座椅控制 / 记忆（cap1 另有主驾与完整前排 UI）。
- 客户已验证座椅+灯光全功能可用的是 baicyber 官方 `v3.29.3-cap1` 16MB 基线，归档在 CAN-UNLOCKER-P4 仓库；本 sru7 仅作 sru6 的自定义修复线实验版。
- 没有实车验证；烧录前请先确认版本。

## 参考

- UI_frontSeatRequests 2026.26.6.5：https://github.com/talas9/tesla-can-signal-db/blob/main/docs/allmodels/2026.26.6.5/veh/ui/ui_frontseatrequests.md
- VCRIGHT_seatStatus：https://github.com/talas9/tesla-can-signal-db/blob/main/docs/allmodels/2026.26.6.5/veh/vcright/vcright_seatstatus.md
