# P4can-No-Reboot v3.29.3-cap1（REV3 · 16 MB）座椅 / 灯光可用基线

来源：baicyber/P4can-No-Reboot 官方 release `v3.29.3-cap1`（2026-12-05）。
Release：https://github.com/baicyber/P4can-No-Reboot/releases/tag/v3.29.3-cap1

## 客户实测

- 整片刷入 `P4can-No-Reboot-v3.29.3-cap1-rev3-16m-full.bin` 后，**前排座椅控制可用**。
- 客户进一步确认：**灯光功能也可用**（灯光整页：手动远光、远光爆闪、后雾灯爆闪、动态刹车灯等 cap1 自带功能）。
- 该固件版本号显示 `v3.29.3-cap1`。

## 哈希与官方发布一致

- `P4can-No-Reboot-v3.29.3-cap1-rev3-16m-full.bin`（16,777,216 B）  
  SHA256：`0FF015826AC43A07FF37B82714A0225F0777BD738546C28F3B0604C28BD741DF`
- `P4can-No-Reboot-v3.29.3-cap1-rev3-16m-ota.bin`（1,617,968 B）  
  SHA256：`C9A21550AE1BACC77E9BC1BA017E3D51CFDBD7F643BA9F26823BB0807EF7EBEA`

以上哈希与 baicyber 官方 release 页面公布的 SHA256 一致（官方为小写）。

## 这版与本项目 CAN-UNLOCKER-P4 sru6 的关系

- `v3.29.3-cap1` 是 **baicyber/P4can-No-Reboot** 的另一条 P4 固件线，新增了**前排座椅调节 / 记忆**（主驾、副驾，0x4E2/0x4E3 读取位置，0x4F3 发送请求）。
- 该座椅模块的源码未在官方仓库公开：README 提到 `seat_control.h` / `seat_control_pure.h`，但仓库 tree 和源码包里没有这两个文件。不能简单把该模块 cherry-pick 到 CAN-UNLOCKER-P4 sru6。
- 我们的 `CAN-UNLOCKER-P4` sru6（v3.35.3.10-sru6）基于另一条 P4can-universal 线，里面有旧的副驾座椅记忆模块（只有副驾，手动只写旧版 0x4F3）和 sru/TLSSC/USB 等自定义修复；**没有** cap1 的完整前排座椅控制。
- 因此需要按需求取舍：
  - **座椅优先**：使用本目录的 cap1 固件（客户已实测座椅可用）；注意它不包含 sru6 的 20 Hz TLSSC、USB 失败清理、无限召唤三路诊断等最近改动。
  - **sru6 优先**：保留 sru6；座椅需另行获得 seat_control 源码或由上游移植。

## 适用与刷机

- 仅适用于 **ESP32-P4 REV3.X（postv3）+ 16 MB Flash + C6**；32 MB、REV1 不要混刷。
- 客户使用的是**整片** USB 线刷（从 0x0 写入 full.bin）；full 会清空 NVS，刷完需重新选择车型（此前的客户为 Model Y Legacy）并重新开启需要的功能。
- OTA 包（`-ota.bin`）仅用于对应 16M/REV3 的已有基础固件升级；若分区不确定，优先 USB 整片。不要把 32M/REV1 包混用。

## 参考

- baicyber/P4can-No-Reboot 官方仓库：https://github.com/baicyber/P4can-No-Reboot
- 官方 v3.29.3-cap1 release 说明中列有前排座椅调节/记忆、无限距离召唤、自动换挡、TLSSC 免重启等。
