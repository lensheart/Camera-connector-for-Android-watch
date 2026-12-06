# v8.9 P0 修复说明

本版本只修 3 个 P0，不包含 P1/P2 的改动。

## 1. WiFi 兜底轮询不再绑定任意 WiFi
- 去掉“SupplicantState=COMPLETED 就算相机”的条件；
- 只有当前 SSID 以 OSMO/DJI/ACTION 开头（相机）才继续；
- 遍历 WiFi transport 网络，绑定第一个 WiFi 网络（避免绑到蜂窝）；
- bind 返回值检查，失败则继续重试；
- disconnectWifi/onDestroy 调用 bindProcessToNetwork(null) 解绑。

## 2. 重连取消旧回调 + Net.start 防重
- MainActivity 增加 wifiCheck/startNet 字段，startWifiCheck/startSessionSoon 保存 Runnable；
- restart 时 removeCallbacks(wifiCheck/startNet)；
- Net 增加 started 标志，start() 改为 declared-synchronized + 防重；
- stop() 重置 started。

## 3. 下载完整性
- downloadOneSync 比较实际读取字节数与 Content-Length，不一致按失败处理；
- 失败/异常时关闭流、删除已插入的 MediaStore 条目/文件（abortGalleryOut）；
- 去掉 IS_PENDING：部分 ROM 的 MediaStore 不接受该列，insert 会返回 null；
- **修正 openGalleryOut 的 null 判断方向**：之前把 `if-nez` 当成“为空”，实际它是在“非空”时跳转，导致 insert 成功后仍走 fallback，外部目录为 null 时就抛 `gallery null`；现已改为 `if-eqz`，只有真正 null/异常才回退；
- insert/open 的异常也被 try/catch 捕获并回退到 App 外部目录（getExternalFilesDir），若外部目录为 null 再回退到内部 files 目录（getFilesDir），避免 NPE/空文件；
- Manifest 去掉 WRITE_EXTERNAL_STORAGE 的 maxSdkVersion=28，Android 11 上可以正常请求/授予存储权限；
- DL EX 日志改为完整异常 toString，便于定位具体为哪个对象 null。

## 未修（仍是已知限制）
- WifiJoiner 的 getConfiguredNetworks/enableNetwork 在标准 Android 11 受限（P1）；
- 首次启动扫描早于定位授权（P1）；
- 进度文字恒 N/N（P1）；
- .MOV 过滤、前台服务/WAKE_LOCK（P1）；
- onFiles 不清 selected（P1）。

> 本包仍是测试密钥签名、debuggable=true，仅用于真机测试。
