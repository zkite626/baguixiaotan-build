八桂小摊 W28 备用包说明
版本: 0.0.2

主展示包位置：
- WindowsDemo/BaguiXiaotan.exe
- WindowsDemo/UnityPlayer.dll
- Android/BaguiXiaotan.apk
- WebGL/index.html
- README.txt
- BackupPackage/checksums_sha256.txt

备用顺序：
1. Windows Demo 作为现场首选。
2. Android APK 作为手机展示备用。
3. WebGL 作为网页展示备用。
4. 说明文件和日志作为排障依据。

当前已知限制：
- Windows 5 分钟现场展示未能在当前 Mac 环境内完成运行复验。
- Android 真机触屏未能复验，因为当前环境没有连接 adb 设备，而且 Unity Android 工具对当前中文路径敏感，已改用 ASCII 临时目录完成构建。
- WebGL 需要支持 Brotli 的静态服务器托管，不能直接双击本地文件。
- 微信小游戏未接入转换链路，按降级处理。
- 三端本轮均已同步使用 `Assets/Art/Logo/app_icon.png` 作为应用图标。
- 本轮构建日志为 `Logs/build_windows_0_0_2_final.log`、`Logs/build_android_0_0_2.log`、`Logs/build_webgl_0_0_2.log`。
