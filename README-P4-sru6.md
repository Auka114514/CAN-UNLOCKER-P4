# P4can v3.35.3.10-sru6 — 修复 sruTick 心跳 epoch（与 S3 v7.4 同一问题）

固件版本号：`3.35.3.10-sru6`。

Codex 对 v7.3 的审查发现 `summon_range_unlock.h::sruTick()` 在已持有 `canTxBarrierMutex` 后再次调用
`canTxEpochSnapshot()`；该函数用 0 超时重取同一把非递归 mutex，失败返回 0，导致 10 Hz 心跳条件永远不成立。
同一段代码也存在于 P4 的 sru5 中（你之前看到的 `hb:0` 与此有关，不只是原厂 0x3DB 10 Hz 节流）。

sru6 改为直接读取已锁定的 `canTxBarrierState.epoch`；其余 sru5 内容不变：

- 0x309 只在 CHASSIS 接受，0x3DB/0x3DC 接受 BODY/CHASSIS/PARTY；
- 每路原始坐标诊断（rx309B/C/P、raw309B/C/P 等）；
- sru3 的 USB 失败清理/诊断接口；
- TLSSC 20 Hz burst 与灯光/座椅优先让路恢复。

请刷 sru6 后重新发 `/api/summon-range/stats`。
