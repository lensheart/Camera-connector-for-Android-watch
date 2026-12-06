# 变更摘要

- 应用名：Osmo Connection（包名不变：com.probe.djiwifi）
- 版本：8.9 / versionCode 89
- 移除未使用的 WiFi 凭据读取相关死代码（不包含可用的取密实现）
- 保留 WiFi 连接状态检测、UDP/DUML 会话、媒体列表与下载链路
- 构建：apktool + resources.arsc STORED + zipalign + 签名

> 本项目为非官方实现，与 DJI 无关联、未获授权；不使用 DJI SDK。
