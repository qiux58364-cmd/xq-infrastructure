# 项目修复与发布日志

本文件记录已经完成的代码修复、生产变更、构建产物与验证结果。

记录规则：

- 每次修复完成后，追加日期、影响范围、改动内容、发布信息和验证结果。
- 不记录密码、令牌、证书私钥、数据库连接串或其他敏感信息。
- APK/IPA 等二进制文件不提交 Git；只记录版本、校验值、发布地址和备份位置。
- 源码修改必须在 Git 工作目录中完成：`xq-platform`、`xq-im`、`xq-infrastructure`。

## 2026-08-20

### XQ：后台福利开关与源码迁移

- 将历史项目中的 XQ 管理后台源码 `admin/`、安装页 `install/` 和项目说明迁入 `xq-platform` Git 工作目录；未覆盖已有 `api`、`Planet`、`xq-shell` 文件。
- 未迁入后台二进制 `admin/planet-admin` 和真实运行配置 `admin/etc/admin-api.yaml`；新增不含密钥的 `admin/etc/admin-api.example.yaml`、`.env.example`，并补充 Git 忽略规则。
- 后台“配置列表”针对 `register_bonus_enabled` 与 `referral_bonus_enabled` 提供“已启用/已关闭”状态标签及确认式“启用/关闭”按钮；仍保留通用编辑入口。
- 发布要求：重新编译并部署 `planet-admin` 与已修改的 `planet-api`；部署后刷新后台配置列表验证两个开关。

### XQ：后台余额调整可记为福利收益

- 修改文件：
  - `xq-platform/admin/internal/types/types.go`
  - `xq-platform/admin/internal/logic/userupdatelogic.go`
  - `xq-platform/admin/internal/model/profit.go`
  - `xq-platform/admin/web/app.js`
  - `xq-platform/api/internal/model/profit.go`
- 修改：后台“调整余额 / 福利天数”新增“记为福利收益（客户端收益记录展示）”复选项，默认不勾选。
- 行为：仅当余额调整为正数且勾选该项时，在同一数据库事务内增加可用余额，并写入一条类型为“福利收益”、说明为“新增福利收银”的收益记录；负数调整或未勾选时不会写入收益记录。
- 影响：客户端既有收益记录接口已支持类型 `3` 的“福利收益”，无需修改 XQ H5 或 APK；后台收益列表同步显示该类型。
- 校验：`go test -run '^$' ./...`（`admin`）和 `node --check admin/web/app.js` 均通过。
- 发布要求：仅需重新编译、部署并重启 `planet-admin`；不需要数据库迁移、`planet-api`、H5 或 APK 发布。

### XQ：后台加余额的可提现控制

- 修改文件：
  - `xq-platform/api/internal/model/user.go`
  - `xq-platform/api/internal/logic/userinfologic.go`
  - `xq-platform/api/internal/logic/withdrawcreatelogic.go`
  - `xq-platform/api/internal/types/types.go`
  - `xq-platform/admin/internal/model/user.go`
  - `xq-platform/admin/internal/types/types.go`
  - `xq-platform/admin/internal/logic/userlistlogic.go`
  - `xq-platform/admin/internal/logic/userupdatelogic.go`
  - `xq-platform/admin/web/app.js`
  - `xq-platform/Planet/src/services/auth.ts`
  - `xq-platform/Planet/src/app/withdraw.tsx`
- 修改：用户表新增 `non_withdrawable_balance`。后台正数加余额时新增“允许提现”选项，默认不勾选；未勾选金额累计为不可提现余额，勾选金额可提现。后台用户列表显示该累计额。
- 提现规则：`可提现金额 = 可用余额 − 累计充值本金 − 不可提现余额`。充值自动到账仍按原逻辑同时增加充值本金，因此默认不可提现。
- 兼容：后台负数扣减余额时，优先同步扣减不可提现余额，避免留下已扣除金额的限制；旧数据的新字段默认 `0`，不会改变旧记录的提现资格。
- 校验：`go test -run '^$' ./...`（`api`、`admin`）、`node --check admin/web/app.js`、`npx tsc --noEmit`（`Planet`）均通过。
- 发布要求：先部署并重启 `planet-api`（自动补充数据库列并启用服务端校验），再部署 `planet-admin`；最后发布 XQ H5。Android APK 壳加载线上 H5，本次无需重新构建 APK。

### XQ：后台余额调整二次确认

- 修改文件：
  - `xq-platform/admin/internal/types/types.go`
  - `xq-platform/admin/internal/logic/userupdatelogic.go`
  - `xq-platform/admin/web/app.js`
- 修改：余额调整弹窗增加即时生效提示、操作确认密码输入框及浏览器二次确认。服务端在开启数据库事务前验证密码，验证失败不会产生任何余额、收益或福利天数变更。
- 默认确认密码：`1234`。可通过服务进程环境变量 `PLANET_ADMIN_ADJUST_PASSWORD` 覆盖，无需改代码；生产环境应在后续改为高强度私密密码。
- 发布要求：重新编译、部署并重启 `planet-admin`。

### XQ：后台余额调整弹窗排版

- 修改文件：
  - `xq-platform/admin/web/app.js`
  - `xq-platform/admin/web/styles.css`
- 修改：将操作提示改为紧凑的黄色提示条；“记为福利收益”和“允许提现”改为横向标准复选框，避免通用输入框样式导致大方块和过高留白。
- 发布要求：仅替换 `planet-admin` 的 `web/` 静态目录并重启 `planet-admin`；无需重新编译 API 或 H5。

### XQ：后台余额调整确认清单

- 修改文件：`xq-platform/admin/web/app.js`。
- 修改：提交前的浏览器确认框改为本次变更清单，展示用户、余额调整、福利天数调整、是否新增福利收益、提现资格及立即生效提示；前端同时阻止“非正数余额调整却勾选允许提现”的无效提交。
- 发布要求：仅替换 `planet-admin` 的 `web/` 静态目录并重启 `planet-admin`。

## 2026-08-19

### XQ：关闭首充与推荐充值福利

- 需求：停止“首次充值赠送福利天数”及“下级首次充值达到上级余额 30% 后赠送上级福利天数”。
- 修改文件：
  - `xq-platform/api/internal/logic/bizconfig.go`
  - `xq-platform/api/internal/logic/rechargenotifylogic.go`
  - `xq-platform/api/internal/svc/servicecontext.go`
- 修改：新增 `register_bonus_enabled` 与 `referral_bonus_enabled` 两个配置开关，默认均为 `false`。
- 行为：开关关闭时，仅跳过相应福利记录、福利天数和福利场资格的创建；正常充值入账、GMPay 回调和已有福利数据不受影响。
- 发布要求：仅需重新编译并部署 `planet-api`；部署后确认生产数据库中的两个开关均为 `false`。

### XQ：GMPay 订单报价与支付金额一致

- 问题：充值页原先用 XQ 本地配置 `exchange_rate` 预估 USDT 金额，而 GMPay 下单后按自身实时汇率计算实际应付金额，两个页面可能不一致。
- 原因：XQ 下单接口已返回 GMPay 的 `actualAmount`，但页面收到订单后立即跳转支付页，没有展示该订单的实际报价。
- 修改文件：
  - `xq-platform/Planet/src/app/recharge.tsx`
  - `xq-platform/xq-shell/src/app/recharge.tsx`
- 修改：
  - “确认充值”只创建 GMPay 订单，不再立即跳转；订单创建前不展示预估汇率或预估 USDT 金额。
  - 创建成功后展示 GMPay 返回的 `actualAmount`（应付 USDT）与由同一订单金额计算的本单汇率。
  - 明确标识“已按此订单锁定，支付页金额一致”，并提供“去支付”及“重新选择金额”按钮。
  - H5、Android APK 壳均使用同一流程；不修改 GMPay、支付接口或订单计算逻辑。
- 校验：Planet H5 TypeScript `tsc --noEmit` 通过；APK 壳经 EAS 云构建成功。
- H5 构建产物：`xq-h5-gmpay-final.tar.gz`，SHA256：`d09847aefc9a492aa73058fd1736607441f8dc5ba2b8e3d5a4871aea654c81c6`。
- H5 发布位置：`https://uuyict.cn/`，应用服务器目录：`/opt/planet/api/web`；回滚备份：`/opt/planet/api/web.backup-20260819_151206`。
- Android 构建：Expo EAS `preview`，Build ID `8c17aa7b-85ab-462e-91e1-aaa2a1e49fca`。
- Android 构建产物：`XQ-1.0.0-gmpay-quote.apk`，SHA256：`8cee51f384d09b0e26e07cbee55d27d1d952381e484f805acd1feadce0a42813`。
- APK 发布位置：`https://999901.cc/planet/app.apk`，应用服务器文件：`/var/www/download/planet/app.apk`；回滚备份：`/var/www/download/planet/app.apk.backup-20260819_153755`。
- 发布验证：H5 首页与 `/v1/time` 正常、`planet-api` 为 active；APK 文件 SHA256 一致，下载链接返回 HTTP 200 和 Android APK MIME 类型。

## 2026-08-18

### XQ：旧版 Vivo 支付页兼容兜底

- 问题：部分旧版 Vivo Android WebView 在 XQ 客户端内打开 GMPay 支付页时持续显示加载动画，无法进入支付页面；较新的 Android 与浏览器可正常访问。
- 原因：XQ H5 使用 `window.location.assign()` 在 APK 内置 WebView 中打开支付链接。旧 WebView 对支付页兼容性不足，且页面级加载错误无法由 H5 可靠判断。
- 修改：`xq-platform/xq-shell/src/app/index.tsx`。
  - 仍优先在 APK 内置 WebView 打开 `agbcqu.cn` 支付页。
  - 支付页面发生网络或 HTTP 加载错误时，自动调用系统浏览器打开同一支付地址。
  - 支付页等待 10 秒后显示“使用浏览器打开”兜底按钮；用户可选择继续等待或改用浏览器。
  - 仅匹配支付域名，不影响 XQ 站内路由、普通 H5 页面、iOS 或新版 Android 的原有流程。
- 校验：TypeScript `tsc --noEmit` 通过。

### XQ Android APK：云构建与发布

- 构建方式统一为 Expo EAS 云端构建；以后不使用 `--local` 本地 Android 构建。
- 构建配置说明已更新：`xq-platform/xq-shell/README.md`。
- Expo 构建：Android `preview`，`versionCode 6`，使用既有 Android 签名证书。
- 构建产物：`XQ-1.0.0-vc6.apk`。
- SHA256：`2eea58a830c42d5c223014f42844a30b24f2a41f73afb1507d4b4d824abe3eab`。
- 生产发布位置：`https://999901.cc/planet/app.apk`。
- 应用服务器文件：`/var/www/download/planet/app.apk`。
- 回滚备份：`/var/www/download/planet/app.apk.backup-20260818_210241`。
- 发布验证：文件 SHA256 一致；HTTP 200；`Content-Type: application/vnd.android.package-archive`。
- 注意：下载响应当前缓存有效期为 1 小时。近期下载过旧 APK 的设备测试新版前，应清除浏览器下载缓存或等待缓存过期。

### 生产数据库：重新上线前的数据清理

- 已做完整 SQL 备份：`/var/backups/planet/pre-reset-20260818_180800.sql.gz`，并完成 gzip 校验。
- `planet_app`：保留系统配置 `configs` 与账号 `13088888888`；该账号余额、冻结额、邀请数、充值额、福利天数、上级关系、提现地址和交易密码均已重置。其余业务用户、充值、提现、交易、收益、邀请和场次数据已清理。
- `im_chat`：保留 `im_admins`、设置和贴纸配置；聊天用户、私聊/群聊消息、群成员、联系人、验证请求和用户贴纸数据已清理。
- 上线验证：`planet-api`、`planet-admin`、`im-server` 均为 active；XQ `/v1/time` 与 XQIM `/api/health` 返回正常。

### 后续记录模板

```md
## YYYY-MM-DD

### 模块名称：简短标题

- 问题：
- 原因：
- 修改文件：
- 发布方式：
- 构建产物与校验：
- 验证结果：
- 回滚位置／注意事项：
```
