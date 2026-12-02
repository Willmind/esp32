# New-MotoNav 1.75C 参考源码

这份归档用于个人非商业学习和复现实验。上游是 Koo0527/New-MotoNav，固定提交为 `d83f935ac40aa75e4c446d1ff7f3bfca73cdaed8`。保留原始许可、源码中的版权声明和 iOS 界面来源说明。商用需要向相关权利人取得许可。 [上游源码](https://github.com/Koo0527/New-MotoNav/tree/d83f935ac40aa75e4c446d1ff7f3bfca73cdaed8) · [原许可](LICENSE.md) · [iOS 界面来源](ios/UI-SOURCE-NOTICE.md)

## 本机验证版本

- **圆屏固件** `v7.12.10-pages.175c.9`。归档中的两处适配对应 GPIO1 屏幕复位、GPIO2 触摸复位和 GPIO11 触摸中断。使用 Arduino ESP32 Core 3.3.10、32 MB Flash、OPI PSRAM 和 `app13M_data7M_32MB` 分区。实机已通过写入校验、启动和触摸初始化。 [1.75C 补丁](../../patches/0009-new-motonav-waveshare-175c.patch)
- **iPhone App** `0.16.0` Build `25`。已使用本机原 App 的 Bundle ID 和签名覆盖安装，实机收到蓝牙校时消息。归档保留上游工程配置与锁定的高德 SDK 版本，复现时按自己的签名配置主 App 和分享扩展。导航还需高德 iOS Key 和真机验收。

归档保存固件源码、iOS 工程源码和上述适配。素材和第三方依赖从固定上游提交获取。源码树中省略了固件 `resources/` 里的图标与品牌素材、iOS 图片及上游面向其它设备的平台工程。本机的证书、Key、Pods、固件二进制、设备备份和日志保存在本地。

## 复现

从此仓库根目录执行，获取完整上游目录与素材，并应用一次 1.75C 补丁。

```bash
git clone https://github.com/Koo0527/New-MotoNav.git New-MotoNav
git -C New-MotoNav checkout d83f935ac40aa75e4c446d1ff7f3bfca73cdaed8
git -C New-MotoNav apply "$PWD/patches/0009-new-motonav-waveshare-175c.patch"
```

在 `New-MotoNav` 目录编译固件。

```bash
arduino-cli compile \
  --fqbn 'esp32:esp32:esp32s3:FlashSize=32M,PartitionScheme=app13M_data7M_32MB,PSRAM=opi,CDCOnBoot=cdc' \
  --libraries firmware/libraries \
  --build-property 'compiler.cpp.extra_flags=-DMOTO_NAV_WAVESHARE_175C -DU8G2_FONT_SUPPORT -DU8G2_USE_LARGE_FONTS -DU8G2_WITH_UNICODE' \
  --build-property 'compiler.c.elf.extra_flags=-Wl,--wrap=xTaskCreatePinnedToCore' \
  --output-dir build/175c firmware/boards/175/MotoNav
```

iPhone 端在 `ios/` 按 `Podfile.lock` 安装依赖后，使用 Xcode 打开 `MotoNav.xcworkspace`。配置自己的签名团队和 Bundle ID，再安装到手机。覆盖已有 App 时沿用该 App 的实际 Bundle ID 与签名团队。
