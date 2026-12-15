# P4can v3.35.3.10-sru8：主驾座椅手动控制（左侧 0x4F3 位）

固件版本号：`3.35.3.10-sru8`，增量基于 sru7 / sru6。

## 新增

- 新增读取 `0x4E2` VCLEFT_seatStatus page 5（主驾，12-bit signed），`/api/seat/stats` 新增 `driverCurrent`、`driverPosFresh`、`driverAction`、`driverTxOk`、`driverTxFail`、`driverYieldCount`。
- 新增主驾手动按住移动，复用的是 `0x4F3` 的左半边位图 + `source=1`：
  - `POST /api/seat/action?action=manual_start&side=left&mask=0x...`
  - `POST /api/seat/action?action=manual_stop&side=left`
  - 左侧位：`0x4,0x8`（前后）、`0x40,0x80`（靠背）、`0x400,0x800`（坐垫角度）、`0x4000,0x8000`（升降）。
  - `side` 省略默认 `right`，兼容旧的副驾接口；`cancel` 停两侧。
- 主驾实体座椅开关 `0x3C2`（page 0、bits 8..22、值=2）立即让位；外部非零 `0x4F3` 同样让位。
- 保留 sru7：副驾 0x4F3 来源位 source=2、0x4E3 page5 有符号解码；sru6：TLSSC 20Hz / USB 失败清理 / 无限召唤三路修复。

## 限制

- 主驾目前只做手动移动；还没有主驾记忆位保存/回位。P4 的前端 Seat 面板也还没有主驾按钮（先走 API）；下一步补 UI 和记忆。
- 尚未实车验证。客户的已验证全功能基线仍是 baicyber `v3.29.3-cap1`（座椅+灯光全功能）；本 sru8 是自定义实验线。
