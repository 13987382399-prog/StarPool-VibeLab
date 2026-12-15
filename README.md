# StarPool VibeLab

《星潭沉眠》是面向 PICO Space Pro / PICO OS 6 的 Android Spatial 体验项目。

本仓库为可构建源码，运行时场景和元素资产位于 `app/src/main/assets/`。仓库不包含 APK、构建缓存、本地 SDK 路径或其他机器相关配置。

## 构建

Windows：

```powershell
./gradlew.bat :app:assembleRelease
```

安装包输出在 `app/build/outputs/apk/`。发布到 Vibe Lab 前，还需要在 Vibe Lab 控制台创建应用、上传签名 APK，并将本仓库的提交 SHA 作为源码版本关联。

## 目标设备

- PICO Space Pro
- PICO OS 6
- ABI：`arm64-v8a`
- Android Spatial SDK：PICO Spatial BOM 6.3.4
