# P4can-universal-noreboot · 16 MB P4+C6 基础适配版

这是早于自定义 SRU 实验线的 ESP32-P4 + ESP32-C6 基础适配版，固件内版本号为 `3.35.3.10`，提供英文和简体中文两套镜像。原始交付工程完整保存在 [`P4can-universal-noreboot-C6-16MB.zip`](P4can-universal-noreboot-C6-16MB.zip)（含源码、构建脚本、双语言固件与原始文档）。

仓库根目录同时保留了原归档 `Final-Build/` 中的四个二进制，均为原归档的直接解包副本，没有重新编译：

| 语言 | OTA 升级包 | 16 MB 整片镜像 |
|---|---|---|
| 简体中文 | [P4can-universal-noreboot.C6.zh-CN.OTA.16MB.REV3.X.bin](P4can-universal-noreboot.C6.zh-CN.OTA.16MB.REV3.X.bin) | [P4can-universal-noreboot.C6.zh-CN.FULLFLASH.16MB.REV3.X.merged.bin](P4can-universal-noreboot.C6.zh-CN.FULLFLASH.16MB.REV3.X.merged.bin) |
| English | [P4can-universal-noreboot.C6.en.OTA.16MB.REV3.X.bin](P4can-universal-noreboot.C6.en.OTA.16MB.REV3.X.bin) | [P4can-universal-noreboot.C6.en.FULLFLASH.16MB.REV3.X.merged.bin](P4can-universal-noreboot.C6.en.FULLFLASH.16MB.REV3.X.merged.bin) |

## 适用硬件

- ESP32-P4 **REV3.X（postv3）**，**16 MB** 板载 Flash，搭配 **ESP32-C6** 协处理器；
- 使用 `app3M_fat9M_16MB` 分区，FQBN 为 `esp32:esp32:esp32p4:ChipVariant=postv3,FlashSize=16M,PartitionScheme=app3M_fat9M_16MB,PSRAM=enabled,USBMode=hwcdc,CDCOnBoot=cdc,FlashMode=qio`；
- 不要用于 C5 协处理器或 32 MB 原版布局；OTA 只接受同一分区布局的固件。整片镜像从 `0x0` 烧录并会清空 NVS/配置，仅用于首次刷机或救砖。

## SHA256

```text
ABF4A672C909F23390D9D8C6FF2A5E810BF4AC472EF1F53C7CCCC4C0EEE76983  P4can-universal-noreboot.C6.en.FULLFLASH.16MB.REV3.X.merged.bin
68F4A2311A6EF27E7B2335B5D62F540E435976194235EB2314405A162159AD51  P4can-universal-noreboot.C6.en.OTA.16MB.REV3.X.bin
D0D8C47D8E33D0EE185F6E42CC98328C3A85DA330D11A1635B53F1C7C75B79CA  P4can-universal-noreboot.C6.zh-CN.FULLFLASH.16MB.REV3.X.merged.bin
EC86FFFC6911525EECA017DD2696E237872BCB7BD3E23E80CEDF688A4B02B017  P4can-universal-noreboot.C6.zh-CN.OTA.16MB.REV3.X.bin
7EA6D9A892EFA1DD4EB296822C0190C291ECE7F4656398AF54A4D9B956AA6E47  P4can-universal-noreboot-C6-16MB.zip
```

## 状态与来源

- 这是早期基础适配版，早于 `sru` 实验线；不包含后续的 20 Hz TLSSC burst、无限召唤多路修复或主驾座椅功能。
- 基于上游 `P4can-universal-noreboot-plus` 工程按 16 MB 板载 Flash、ESP32-C6 协处理器及其与 P4 的 SDIO 连线进行适配；原工程说明、第三方声明与许可见归档中的 `README.md`、`THIRD_PARTY.md`、`LICENSE` 等文件。
- 本仓库归档的是原始编译产物，本次未重新编译或进行新的实车验证。仅用于封闭场地研究与台架测试。
