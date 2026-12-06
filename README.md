手表相机连接器（Watch Camera Connector）
在 Android 手表上连接你自己的 DJI Osmo 相机，浏览并下载相机中的照片/视频。

维护者：lensheart

非官方项目：与 DJI（SZ DJI Technology Co., Ltd.）无任何关联，未获授权、未获背书。
“DJI”“Osmo”是其各自权利人的商标，本项目仅用来说明兼容性。
本项目不是 DJI 官方产品，不包含 DJI SDK、DJI 代码、固件或素材。

当前状态
早期开发版本，源码公开，不提供预编译 APK。

已在以下环境验证到“连接相机 + 拉取媒体列表”：

手表：Android 11 / 378×496 / 219 dpi / 32 位；
相机：DJI Osmo Action 5 Pro（SSID 形如 OsmoAction5Pro…）。
下载保存路径仍在不同 ROM 上适配（MediaStore / 外部目录 / 内部目录回退），请以真机日志为准。

功能
BLE 扫描、选择、连接相机；
复用系统已保存的相机 WiFi 热点（不读取相机密码）；
TCP-7001 poke + UDP DUML 会话；
拉取媒体清单（SD 卡 / 内置存储，store 0/1）；
选择照片/视频下载到手表；
屏幕内日志，便于真机排障；
下载完整性校验与失败清理。
不是什么
不读取、不复制、不存储相机 WiFi 密码；
不修改相机固件，不格式化存储；
不提供绕过配对/访问他人设备的能力；
不是 Wear OS 专属应用，不依赖 Wear OS 服务。
使用前提
相机为你本人所有；
手表为 Android 8.1+（验证基线 Android 11），屏幕按 378×496 设计；
先在手表系统 WiFi 中连接并保存相机热点（App 内没有密码输入框）；
授予定位权限（BLE/WiFi 扫描需要）和存储权限；
首次连接需在相机屏幕确认配对。
连接流程：

BLE扫描→选择相机→检查WiFi→绑定相机热点
→ UDP/DUML 会话 → 媒体列表 → 选择文件 → 下载
构建
本仓库是 smali + apktool 工程，不是 Gradle 工程。

.\tools\build.ps1-keystore D：\keys\release.jks-alias release
没有 keystore 时只出 unsigned/aligned 包：

.\tools\build.ps1 -SkipSign
详细步骤、常见错误（resources.arsc 必须 STORED、签名不一致等）见：

docs/BUILD.md
tools/README.md
构建需要：JDK 17+、apktool、Android SDK build-tools、Python 3。

目录
没有任何的
apktool.yml
smali/com/probe/djiwifi/#67个smali
res/                         # 图标与 public.xml
docs/ARCHITECTRURE.md#架构、链路、协议、限制
docs/BUILD.md#构建与验证
docs/GITHUB-UPLOAD.md        # 手机上传 GitHub 流程
工具/#重新打包/构建/验证/密钥库
CHANGES.md
FIXES.md
工作原理
一句话：

BLE发现相机→复用已保存的相机热点→UDP/DUML会话
→ 拉媒体清单 → HTTP 下载 → 写入相册/App 目录
不依赖 DJI SDK；协议理解来自公开资料与自己的空口观察。

详见 docs/ARCHITECTURE.md。

已知限制
没有 App 内 WiFi 密码输入，依赖系统已保存热点；
首次启动扫描可能早于定位授权，首屏可能空列表/延迟；
进度文字在部分阶段可能显示 N/N；
媒体清单只收 JPG/JPEG/MP4，.MOV 等扩展名可能不显示；
没有前台服务/WAKE_LOCK，长视频下载在息屏/后台可能被打断；
不同 Osmo 机型的端口/清单格式可能不同，当前按目标机型适配；
下载保存路径在部分 ROM 上仍需验证。
Prior art / 致谢
本项目的协议理解参考了以下公开资料：

KonradIT/osmosis（MIT）：DJI Osmo 媒体协议文档 MEDIA_PROTOCOL.md；
OsmoWatch / DJI-Mimo-watch-app（MIT）：Wear OS 手表端取片实现；
DJI R SDK 公开文档（协议文档受 DJI EULA 约束）。
本项目为独立实现，不包含上述项目的源代码；如果后续引入其代码，会保留对应许可证与版权声明。

安全与隐私
不收集、不上传用户数据；
相机 WiFi 密码不由本 App 读取/保存；
日志只保存在本机，供排障使用；
请勿用于他人设备或未经授权的访问。
许可证
MIT License，见 LICENSE。

“DJI”和“Osmo”是 SZ DJI Technology Co., Ltd. 的商标。
本项目为非官方项目，与 DJI 无关联，未获其授权、认可或背书。
