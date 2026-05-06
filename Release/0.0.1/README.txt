八桂小摊 W28 发布包说明
生成时间: 2026-05-06 22:59:32

Windows Demo:
- 目录: Builds/Release/WindowsDemo
- 启动程序: BaguiXiaotan.exe

Android:
- 目录: Builds/Release/Android
- 安装包: BaguiXiaotan.apk

WebGL:
- 目录: Builds/Release/WebGL
- 入口页: index.html
- 本地验证需用支持 Brotli 的静态服务托管后再用 Chrome 打开

微信小游戏:
- 当前工程尚未接入微信转换链路；如需导出，请提供或确认微信小游戏转换 SDK / 团结引擎方案后再继续。

当前证据：
- Windows Demo 已重新打包，日志 `Logs/rebuild_windows_release.log` 显示构建成功；当前 Mac 环境未完成 Windows 5 分钟展示复验。
- Android APK 已通过 ASCII 临时路径重新打包并同步回本目录，日志 `Logs/rebuild_android_release.log` 显示构建成功；当前环境未连接 adb 设备，未做真机触屏复验。
- WebGL 已重新打包到本目录根层级，日志 `Logs/rebuild_webgl_release.log` 显示构建成功；此前已在 Chrome 中验证可加载运行。
- 三端发布设置均已使用 `Assets/Art/Logo/app_icon.png` 作为应用图标。
