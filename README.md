# 一涟 · SmartHydration

把常用的杯子放回桌面，杯垫通过蓝牙传回重量，一涟估算饮水量。蓝莓是应用内的猫咪助手。你可以和它约定提醒时间，也可以只与指定的好友分享进度。

**Android 4.4.6（92）** · 2027-01-01 · Android 7.0+ · 内测版

[下载安装包](https://github.com/zhaomy1230/SmartHydration/releases/download/v4.4.6-92/Yilian-v4.4.6-92.apk) · [发布页](https://github.com/zhaomy1230/SmartHydration/releases/tag/v4.4.6-92) · [下载构建 92 源码](./Yilian92-source.zip?raw=true) · [项目报告](REPORT.md) · [许可范围](LICENSE)

安装包 SHA-256  
`99c47667f8275aeb9677a4b399416a4046d2f250f5275e4a7d71ddbbf17f080a`

### 怎么体验

1. 没有杯垫也可以手动记水，看看今日进度，再撤销刚才的记录。
2. 在提醒诊断中分别试横幅和 60 秒后台定时测试。按 Home 回桌面，先观察通知，再重新进入应用看回调时间。
3. 有配套硬件时，在设备页面连接杯垫，用同一只水杯取放并核对记录。倒水、续水和喝水可能产生相同的重量变化。数据只供个人记录。

### 怎样读源码

解压 Yilian92-source.zip。Android 与 Flutter 代码在 android 和 lib，接口实现在 backend，测试在 test，联调固件和协议在 firmware。主分支另保留 SmartHydration-source.zip 作为构建 84 历史快照，发布标签的自动生成源码包对应安装包分发分支，请使用上面的 92 版源码链接。

公开副本移除了本机路径、构建缓存和签名配置文件，云环境 ID 使用 your-cloudbase-environment 占位。图标和代码保留，猫咪图片与视频不单独授权。在本地复核时，将本页签名 APK 放在源码根目录，再执行以下命令恢复应用资源。正式连接云服务需要自行配置环境，切勿将私钥写入客户端。

```sh
python restore_assets.py Yilian-v4.4.6-92.apk
flutter pub get
flutter test test/acceptance91_test.dart
flutter build apk --debug
cd backend
npm ci
npm test
```

调试应用与正式安装包签名不同。外壳、固件和标定应当与自己的接线和器件核对。详见源码包内 README.md 及 firmware/BLE-Offline-v2.md。
