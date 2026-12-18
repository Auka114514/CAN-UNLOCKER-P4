# P4can v3.35.3.10-sru5（ESP32-P4 16MB C6 REV3.X）— 召唤坐标诊断

固件版本号：`3.35.3.10-sru5`。

## 从你发来的 sru4 数据看到的事实

`/api/usb-mode/stats`：

- passive false、adminHold false、allRunning true、onlineMask 15、extraFresh true；
- fwVersion `3.35.3.10-sru4`；profile 3 = Model Y Legacy，BODY+CHASSIS+PARTY，STALK。

`/api/summon-range/stats`：

- enabled true、state active、car/stock/goal 全部 valid+fresh；
- rx309=674、rx3db=976、rx3dc=356；
- **modified=974、txFail=0** → 补发帧确实发出去了；
- **hb=0**：因为原厂 0x3DB 约 10 Hz 且几乎每帧都收到，每次 `sruObserve` 都立即发送，
  `sruTick` 的 100 ms 心跳被 `sruLastTxMs` 节流；这是正常现象，不是故障；
- **stockM=99999、goalM=99999** → 车辆坐标与手机/目标坐标距离 >100 km，说明
  **坐标字节解出来是错的**，不是发送失败。

## sru5 的修改

### 1）0x309 只接受 CHASSIS

sru4 把 `sruObserve` 放宽到 BODY 后，BODY 上如果存在标准 11-bit 的 `ID309DAS_object`
（与真实 GPS 0x309 同 ID），它会被当成车辆 GPS 覆盖 `sruCarRaw`，导致：

- `rx309` 计数正常、`carValid=true`；
- 但坐标是 DAS 物体数据 → `stockM/goalM = 99999`；
- 替换到 0x3DB 的是垃圾坐标 → 召唤半径不变。

sru5：**0x309 只在 CHASSIS 上接受**；0x3DB/0x3DC 接受 BODY / CHASSIS / PARTY，
按收到帧的总线回发。

### 2）增加每路总线诊断

`/api/summon-range/stats` 新增：

- `rx309B / rx309C / rx309P`：三路各收到多少 0x309；
- `rx3dbB/C/P`、`rx3dcB/C/P`；
- `raw309B/C/P`、`raw3dbB/C/P`、`raw3dcB/C/P`：最后一帧的 16 位 hex。

拿到 raw hex 就能确认哪一路才是真实 GPS 与手机坐标（看解出的经纬度是否合理）。

## 请刷 sru5（仅 OTA）后发回

1. `http://192.168.4.1/api/summon-range/stats`（现在含每路 raw hex）；
2. `http://192.168.4.1/api/seat/stats`；
3. `http://192.168.4.1/api/lighting/stats`。

如果 sru5 后 `stockM/goalM` 变成小距离、`rx309C>0`，说明召唤坐标已经正确。
如果 `rx309C=0` 而 `rx309B>0`，说明这辆车 0x309 在 BODY，但 BODY 的 0x309 可能是 DAS object
（raw 值会显示），需要再选正确来源。

## 编译

app 1,641,754 B / 3 MB（52%），全局变量 150,432 B（45%）。
