# P4can v3.35.3.10-sru3（ESP32-P4 16MB C6 REV3.X）— 诊断 + 发送门控修复

固件内版本号：`3.35.3.10-sru3`。

## 先说结论：我复查发现 sru2 的 USB 修复没有真正生效

sru2 只增加了 `canUsbFinishMode()` 函数，但 `canUsbModeService()` 末尾的旧逻辑没有被替换，
`canUsbRequestMode()` 也没改——**等于 sru2 的 USB 修复是空补丁**。
sru3 已真正接到调用点，并加入 Web 侧诊断/恢复接口。

## sru3 修改

1. **USB logger 模式切换真正接入失败清理**：
   - `canUsbModeService()` 末尾统一调用 `canUsbFinishMode(ok)`；
   - 失败时恢复切换前 `canUsbPassive` 状态，并回滚 NVS 的 PASSIVE 状态；
   - 重新计算 `canTxAdministrativeHold`，清 `canUsbTransitionHeld`；
   - `canUsbRequestMode()` 在 mutex 内重新检查 pending/transition，设置
     `canUsbModeTargetPassive/canUsbModeStartMs`；保存失败走失败清理；
   - supervisor 增加 8 秒硬超时。
2. **新增 USB 模式诊断与恢复接口**（客户浏览器直接打开即可）：
   - `GET /api/usb-mode/stats`：
     返回 `passive / transitionHeld / modePending / adminHold / canEnter / allRunning /
     onlineMask / extraFresh / yl / epoch / fwVersion`；
   - `GET /api/usb-mode/normal`：立即请求切回 NORMAL（返回 stats JSON）；
   - `GET|POST /api/usb-mode/set?passive=0|1`。
3. **恢复 TLSSC 优先让路中的原厂帧让路**：
   - `tlssNrPriorityYieldDue()` 恢复“车端 0x331 新鲜 + echo 成功时返回 false”，
     避免 20 Hz 持续 burst 让 lighting / 座椅任务一直让路；
   - TLSSC 自己的 `tlsscNrTick()` 仍是 20 Hz 连续 burst（不受此影响）。
4. **保留**：无限距离召唤、0x309/0x3DB BODY+CHASSIS 接收、0x249 爆闪释放条件 `stalkFresh`。

## 客户刷完后请按顺序做

1. 确认刷的是 **OTA 文件**（`...sru3...16MB-OTA.bin`），不是 FULLFLASH；
2. 浏览器打开 `http://192.168.4.1/api/usb-mode/stats`，把结果发我；
3. 如果 `passive:true`：直接打开 `http://192.168.4.1/api/usb-mode/normal`，
   再打开 stats 确认 `passive:false / canEnter:true`；
4. 如果 `onlineMask` 不是 15 或 `allRunning:false`：查 `/api/profile/status` 的
   `profileName` 是否为 **Model Y Legacy**，以及三路 CAN 是否都收到帧；
5. 再看 `/api/lighting/stats`、`/api/seat/stats`、`/api/summon-range/stats`；
6. 如果之前刷过 **FULLFLASH**：NVS 会被清空，车型 profile、座椅记忆位、灯光权限、
   召唤开关都会恢复默认——需重新选择 **Model Y Legacy** 并重新保存座椅位置/打开开关。

## 为什么“四个一起坏”很可能是同一个总门控

P4can 所有 BODY TX（座椅、爆闪、AP 远光）以及召唤补发都要过：

```
!canTxAdministrativeHold && !canUsbPassive() && p4CanAllRunning()
```

其中 `p4CanAllRunning()` 需要三路控制器 online + extraFresh。只要
`passive / adminHold / 某一路 offline` 任一成立，所有这些功能就一起失效；
同时已点亮的爆闪因为释放帧发不出去而关不上。先看 `/api/usb-mode/stats` 能直接定位。

## 编译信息

- app 1,640,808 B / 3 MB（52%），全局变量 150,320 B（45%）；
- 目标 postv3 + 16MB + C6 + 中文。
