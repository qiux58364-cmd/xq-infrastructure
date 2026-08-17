# App OTA 分发页（iOS + Android）

一个页面同时支持两个平台：iOS 走 `itms-services://` 协议在线安装，Android 直接下载 apk。页面自动识别设备类型显示对应按钮。

## 目录文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 分发页，自动识别 iOS / Android，无需修改 |
| `manifest.plist` | iOS 安装清单（Android 不需要） |
| `app.ipa` | iOS 安装包（需自行上传，企业签名或 Ad Hoc 签名） |
| `app.apk` | Android 安装包（需自行上传，已签名） |
| `icon.png` | 应用图标（需自行上传，建议 512×512） |

## 部署步骤

1. **上传文件**：把本目录全部文件连同签名后的 `app.ipa`、`app.apk`、图标 `icon.png` 上传到 HTTPS 站点的同一目录，例如 `https://example.com/install/`。

2. **修改 manifest.plist**（仅 iOS 需要）：把两处 `https://YOUR_DOMAIN/...` 替换为 ipa 和图标的真实完整地址（必须是绝对 URL）。

3. **按需修改版本信息**：plist 中的 `bundle-version`、`title`、`bundle-identifier`（已预填 `com.syu491437.app`，与实际包保持一致）。

4. **访问安装**：手机浏览器打开 `https://example.com/install/`，点对应按钮即可。

## 平台要求

**iOS**
- 必须 HTTPS，证书受系统信任（自签名证书会安装失败）。
- ipa 必须是 **企业签名（Enterprise/In-House）** 或 **Ad Hoc 签名** 的包；Ad Hoc 要求设备 UDID 已加入描述文件。
- 企业包首次打开需在 设置 → 通用 → VPN与设备管理 中信任证书。
- 需用 Safari 访问。

**Android**
- 建议 HTTPS（http 也能下载，但浏览器可能拦截并提示不安全）。
- apk 必须已签名（`apksigner` / `jarsigner`），未签名包无法安装。
- 覆盖安装要求新包与已安装包签名一致，且 `versionCode` 递增。
- 用户需允许浏览器「安装未知来源应用」。

**通用**：微信内置浏览器对两者都有限制，页面会自动提示「在浏览器打开」。

## 常见问题

- **iOS 点击安装无反应**：manifest.plist 里的 ipa URL 写错或不是 HTTPS。
- **iOS 图标灰色「无法安装」**：签名失效（掉签）、UDID 未授权，或 plist 中 bundle-identifier 与 ipa 实际不一致。
- **Android 下载的是 .zip / 无法打开**：服务器把 apk 的 Content-Type 发错了。Nginx 确认 mime.types 包含 `application/vnd.android.package-archive apk;`。
- **Android 提示「应用未安装」**：签名与已装版本不一致，先卸载旧版再装。
- **Nginx 环境**确认 `.plist` 以 `text/xml` 或 `application/xml` 返回即可。
