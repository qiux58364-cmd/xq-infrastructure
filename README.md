# XQ Infrastructure

本仓库保存 XQ / XQIM 的部署、运维与发布资料，不保存业务源代码和生产密钥。

## 目录

- `docs/`：部署、回滚、变更记录。
- `download-pages/xq/`：XQ 下载页模板。
- `download-pages/xqim/`：XQIM 下载页模板。

## 安全规则

- 只提交配置模板，例如 `.env.example`；绝不提交 `.env`、证书、私钥和真实密码。
- APK、IPA、备份和发布压缩包通过下载服务器或 GitHub Releases 分发，不提交到 Git。
- 服务器专用的 Nginx、systemd、stunnel、Docker 配置应先去除真实 IP、域名、账号和密钥后再加入仓库。
