# P4can v3.35.3.10-sru4（ESP32-P4 16MB C6 REV3.X）

固件版本号：`3.35.3.10-sru4`。

## 复查发现并修复的问题

### 1）无限距离召唤：BODY 接收路径漏了 `sruObserve()`（sru4 修复）

sru3 把头文件里的总线过滤放宽到 `BODY + CHASSIS`，但 **CAN A（BODY）的 RX 循环里根本没有调用
`sruObserve()`**；只有 CAN B（CHASSIS）和 EXTRA 路径有调用。

P4can 标准拓扑下：CAN A = BODY，CAN B = CHASSIS。若老款 Model Y 的 `0x309/0x3DB` 走 BODY，
sru3 永远看不到 → `rx309/rx3db` 为 0，召唤仍是 15 m。

sru4 在 `can_runtime.h` 的 CAN A 标准帧处理块（`lightingObserve` 同一处）加入：

```cpp
sruObserve(rxf.bus,rxf.can_id,rxf.can_dlc,rxf.data,countryRxEpoch,prefetchedRxMs[bi]);
```

现在三条路径都会观测：CAN A（BODY）、CAN B（CHASSIS）、EXTRA（标准车型为 PARTY，YL 为 BODY）。

### 2）sru3 已修复、sru4 保留的内容

- USB logger 模式切换真正接入 `canUsbFinishMode()`（sru2 只是加了函数，未接调用）；
- 失败回滚 NVS PASSIVE、清 transition、重算 adminHold；supervisor 8 秒超时；
- `/api/usb-mode/stats`、`/api/usb-mode/normal`、`/api/usb-mode/set?passive=0|1`；
- TLSSC 20Hz 连续 burst 保留；`tlssNrPriorityYieldDue()` 恢复“车端 0x331 新鲜+echoOK 时让路”，
  避免 lighting/座椅任务被 high priority 一直压住；
- 0x249 爆闪释放条件 `stalkFresh` 保留。

## 刷 sru4 后请按顺序看

1. `http://192.168.4.1/api/usb-mode/stats`
   - `passive` 应为 false、`adminHold` false、`allRunning` true、`onlineMask` 15；
   - 若 `passive:true`，打开 `http://192.168.4.1/api/usb-mode/normal`；
2. `http://192.168.4.1/api/profile/status` 的 `profileName` 应为 **Model Y Legacy**；
3. `http://192.168.4.1/api/summon-range/stats`
   - 打开开关后看 `rx309 / rx3db / modified / hb / txFail / carValid / stockValid / carM / goalM`；
   - 只要 `rx309` 或 `rx3db` 为 0，说明该帧不在这三条总线，需要看实际抓包；
4. `/api/seat/stats`、`/api/lighting/stats` 看 `posFresh / tmplFresh / txOk / txFail`。

如果之前刷过 **FULLFLASH**，NVS 会清空：需重新选择 **Model Y Legacy**、
重存座椅位置、重开灯光/召唤开关；OTA 不会清 NVS。

## 构建

app 1,640,830 B / 3 MB（52%），全局变量 150,320 B（45%）。
仅发 `...sru4...16MB-OTA.bin`，不要发 fullflash。
