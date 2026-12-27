# SmartHydration · 蓝莓智能杯垫

喝水后，把杯子放回原处。杯垫将取杯前后的稳定重量传给 Android，手机估算这次减少了多少水。例如 650 g → 空载 → 530 g，目标是只产生一笔约 120 mL 的记录。倒水、换杯与喝水可能产生相似信号，结果仅用于个人记录。

**Android 4.3.1+84 · 研究原型 · 2026-12-27**  
[项目结题报告](REPORT.md) · [下载完整软件源码包](https://github.com/zhaomy1230/SmartHydration/raw/refs/heads/main/SmartHydration-source.zip) · [MIT 许可范围](LICENSE)

## 快速复核

下载并解压源码包，进入含 pubspec.yaml 的目录。以下命令按项目根目录执行，不依赖私人云环境。

```sh
# Python 3，标准库。静态协议检查与模拟数据，不需要连接硬件
python firmware/tests/host_protocol_test.py

# Node.js 22.5+，使用本地测试环境
cd backend
npm ci
npm test
cd ..

# Flutter，需匹配 pubspec.yaml 中的 Dart SDK 并配置 Android SDK
flutter pub get
flutter test test/release84_test.dart
flutter test test/ble_hotfix_10hz_fullchain_test.dart
flutter run -d <android-device-id>
```

Windows 上 SQLite FFI 用例需要系统可加载 sqlite3。首次启动可先体验本机手动记录。若要运行本地后端，在 backend 目录执行 npm run dev，开发环境默认使用 SQLite 和端口 8080。服务凭据只在本地环境中配置，不要提交到 Git。

## 源码导航

|路径|建议先看什么|
|---|---|
|lib/services/device/|从 stability_analyzer.dart 读稳定平台判断，再看 drink_event_pipeline.dart 如何入账|
|lib/data/|账号分区、事件存储与重复写入处理|
|lib/ui/|首页、好友、聊天与设备交互|
|android/|原生 BLE 桥接、通知及 Gradle 配置|
|backend/src/ 与 backend/cloudbase/|Fastify 路由、服务与 001 至 010 数据库脚本|
|firmware/|ESP32 参考固件与主机端协议测试|
|test/、backend/test/ 与 docs/|模拟输入、回归用例、复测日志及限制|

## 复现范围

公开版以构建 84 的代码为基础，环境名已换成 smarthydration-test-xxxxxxxxxxxx。使用自己的测试项目替换占位符。自行配置 HYDRATION_CHAT_API_URL 和 HYDRATION_SOCIAL_API_URL 等构建参数，按 backend/src/config.js 配置后端。切勿把模型密钥放入客户端。数据库脚本须先在隔离环境核对权限和依赖。verify-*.mjs 可能产生远程写入，不属于上述离线复核步骤。

不分发个人账号、签名材料、原版角色图像和视频。角色图片路径使用项目自带启动图占位，视频目录仅保留说明。未复验公开版的完整 Android 打包、视频降级及全部界面测试。固件为联调参考，接线、去皮和标定均需按具体硬件确认。不要将模拟结果作为实物精度证明。

后端和协议测试结果见源码包 docs/verification.md。历史签名包的测试结论不能自动转移到更换配置后的新构建。