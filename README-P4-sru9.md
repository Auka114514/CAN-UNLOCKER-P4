# P4can v3.35.3.10-sru9：主驾记忆位 / 回位

固件版本号：`3.35.3.10-sru9`，增量基于 sru8。

## 新增

- `save_unoccupied / save_occupied` 加 `side=left`：使用 `0x4E2` 的 `driverPos`，写入 `seatmem/dunocc`、`seatmem/docc`。
- `recall_unoccupied / recall_occupied` 加 `side=left`：左侧位闭环 `seatClosedLoopMaskLeftPure` + source=1，50 ms 步进、25 s 上限，到点零请求并标记 reached。
- `/api/seat/stats` 新增 `driverUnoccupiedSlot` / `driverOccupiedSlot`。
- 副驾自动触发在 `driverAction != IDLE` 时暂停，避免两侧争用同一 0x4F3。
- 保留 sru8 的主驾手动移动 / 0x3C2 实体键让位，以及 sru7 的副驾 source=2 / 有符号解码、sru6 的全部自定义修复。

## 限制

- 主驾没有自动占位触发/自动回位（只做手动 + 记忆位），P4 前端 Seat 面板也还没加主驾按钮；目前走 API。
- 未实车验证。客户已验证全功能可用的仍是 baicyber `v3.29.3-cap1`（座椅+灯光全功能）；本 sru9 是自定义实验线。
