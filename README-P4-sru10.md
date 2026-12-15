# P4can v3.35.3.10-sru10：前端主驾座椅控制 / 记忆 UI

固件版本号：`3.35.3.10-sru10`，增量基于 sru9。

## 新增

- 中文 P4 座椅页面新增「主驾座椅（手动 + 记忆位）」区：主驾四轴当前位置、两档已存位置、TX/让行统计、保存/回位按钮、8 个按住方向键。
- 主驾按钮调用现有 API 并带 `side=left`：保存/回位使用 sru9 的 NVS `dunocc/docc`、左侧闭环 + source=1；方向键调用 `manual_start/manual_stop`，使用左侧位并写 `source=1`。
- 原副驾区域保持：source=2、有符号位置、自动便利进出、手动微调。停止按钮 `cancel` 停两侧。
- 前端仅改中文仪表盘 `zh-CN/dashboard_source.zh-CN.html`，并已通过 `tools/build_dashboard.py` 重新压缩嵌入 `index_html.h`。

## 限制

- 主驾仍不支持自动占位 / 自动回位（cap1 也只对副驾自动）；只有手动 + 记忆位。
- 未实车验证。
- 内存/全局变量：app **1,645,674 B（52%）**，全局变量 **150,496 B（45%）**。
- 客户已验证全功能可用仍是 baicyber `v3.29.3-cap1`（座椅+灯光全功能）；本 sru10 是自定义实验线。
