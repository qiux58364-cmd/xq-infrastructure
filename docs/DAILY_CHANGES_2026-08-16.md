# 2026-08-16 XQ / XQIM 修改记录与部署说明

> 日期：2026-08-16  
> 范围：今日确认及完成的 XQ、XQIM 前后端修改  
> 生产架构：Android 使用远程 H5 WebView 壳；iOS 使用远程 H5 WebClip

## 1. 今日变更概览

今日修改涉及以下项目：

| 项目 | 主要内容 | 是否需要部署 |
| --- | --- | --- |
| XQIM Server | 私聊、撤回、管理接口与 Socket 事件 | 是 |
| XQIM Admin | 消息复制、聊天管理、贴纸管理与上传 | 是 |
| XQIM H5 | 复制、撤回、联系人、未读、图片预览、键盘适配 | 是 |
| XQIM Android 壳 | 安卓键盘窗口调整模式 | 建议重新构建 APK |
| XQ API | epusdt 充值回调逻辑 | 是 |
| XQ H5 | 首页下拉刷新、禁止缩放、充值等待及防重复提交 | 是 |

---

## 2. XQIM Admin 修改

### 涉及文件

```text
planet-im-main/planet-im-main/im-admin/src/utils/clipboard.js
planet-im-main/planet-im-main/im-admin/src/utils/api.js
planet-im-main/planet-im-main/im-admin/src/views/AdminChatRoom.vue
planet-im-main/planet-im-main/im-admin/src/views/UserChat.vue
planet-im-main/planet-im-main/im-admin/src/views/Stickers.vue
```

### 功能变更

- 增加统一剪贴板工具：
  - 优先使用 `navigator.clipboard.writeText`。
  - 不支持 Clipboard API 时回退到 `document.execCommand('copy')`。
- 管理端群聊和私聊增加文本消息复制功能。
- 管理端支持消息撤回。
- 私聊工作台支持联系人会话、未读提示、图片和贴纸发送。
- API 工具增加 `FormData` 文件上传方法。
- 表情包管理支持创建、删除、批量上传。
- 贴纸支持 JPG、PNG、GIF、WebP 和 MP4。

### 需要验证

- 右键文本消息后可以复制。
- 图片、视频和贴纸消息不显示“复制”。
- 管理员撤回消息后，用户端实时显示撤回状态。
- 批量上传贴纸成功，超过 20 MB 或错误格式时返回明确错误。

---

## 3. XQIM H5 修改

### 涉及文件

```text
planet-im-main/planet-im-main/im-h5/src/utils/clipboard.js
planet-im-main/planet-im-main/im-h5/src/views/ChatRoom.vue
planet-im-main/planet-im-main/im-h5/src/views/PrivateChat.vue
planet-im-main/planet-im-main/im-h5/src/views/Contacts.vue
planet-im-main/planet-im-main/im-h5/src/views/TabLayout.vue
planet-im-main/planet-im-main/im-h5/src/main.js
planet-im-main/planet-im-main/im-h5/src/assets/style.css
```

### 3.1 消息复制与撤回

- 群聊和联系人私聊支持长按或右键复制文本消息。
- 用户只能撤回自己的消息。
- 私聊撤回存在两分钟限制。
- 复制成功后显示短暂提示。
- 剪贴板兼容 Android WebView 和 iOS WebClip。

### 3.2 联系人与未读消息

- 联系人页面区分“最近私信”和“联系人”。
- 联系人 Tab 显示私信未读数量。
- 收到 Socket 私信后实时增加未读数量。
- 进入对应会话并标记已读后清除角标。
- 联系人列表过滤当前用户自身。

### 3.3 联系人私聊图片放大

修改前只有群聊图片可以点击放大，私聊图片无法预览。

修改后：

- 点击私聊中的图片进入全屏预览。
- 图片最大尺寸限制为可视区域的 92%。
- 保持图片比例完整显示。
- 点击黑色背景关闭预览。
- 使用与群聊一致的淡入淡出动画。
- 图片启用懒加载。

### 3.4 安卓手写输入法遮挡修复

问题表现：

- Android 客户端使用手写输入法时，软键盘覆盖聊天输入框。

修复内容：

- 使用 `window.visualViewport.height` 动态维护 CSS 变量 `--app-height`。
- 监听窗口和可视视口的 `resize` 事件。
- `#app` 优先使用动态可视高度。
- 保留 `100dvh` 和 `100vh` 作为兼容回退。
- 保留刘海屏安全区域。

H5 修复部署后，现有 APK 会直接加载新页面，无需重新安装即可测试。

---

## 4. XQIM Android 壳修改

### 涉及文件

```text
planet-im-main/planet-im-main/xqim-shell/app.json
```

### 修改内容

```json
"softwareKeyboardLayoutMode": "resize"
```

同时明确配置：

- Android 状态栏使用深色背景和浅色文字。
- 关闭透明状态栏，避免与键盘 `resize` 模式冲突。

### 发布影响

这是原生 Android 构建配置，只有重新执行 EAS Build 并覆盖安装新版 APK 后才会生效。

H5 动态视口修复可以先解决多数设备问题；为保证不同品牌手机和手写输入法一致，建议后续发布新版 XQIM APK。

---

## 5. XQIM Server 修改

### 涉及文件

```text
planet-im-main/planet-im-main/im-server/src/routes/admin.js
planet-im-main/planet-im-main/im-server/src/routes/private.js
```

用户提供的 `im-server/src/routes/admin.js` 为同一项目的路径简称。

### 功能变更

- 增加或完善管理员群聊消息、私信会话和撤回接口。
- 增加私信分页、发送、已读和未读计数。
- 用户私聊消息增加两分钟撤回限制。
- 管理员撤回不受用户端时间限制。
- 增加联系人管理接口。
- 增加表情包和贴纸管理接口。
- 上传接口支持 JPG、PNG、GIF、WebP 和 MP4，限制 20 MB。
- 通过 Socket 推送新消息、撤回和管理员私信通知。

### 发布影响

Node.js 服务不需要编译。

- 如果 `package.json` 和 `package-lock.json` 没有变化，无需重新安装依赖。
- 上传修改后的源代码。
- 重启 `im-server.service`。

---

## 6. XQ API 修改

### 涉及文件

```text
planet-app-main/planet-app-main/api/internal/logic/rechargenotifylogic.go
```

### 功能变更

- 校验 epusdt 回调签名。
- 校验商户 PID。
- 在事务中锁定并更新充值订单。
- 充值成功后增加用户余额和累计充值金额。
- 处理首次充值奖励。
- 处理邀请人奖励。
- 写入相应的用户奖励记录。
- 重复回调保持幂等，避免重复入账。

### 需要重点验证

- 正确签名可以入账。
- 错误签名或错误 PID 被拒绝。
- 相同订单重复回调不会重复增加余额。
- 首次充值奖励只发放一次。
- 邀请奖励条件和发放天数正确。

---

## 7. XQ H5 修改

### 涉及文件

```text
planet-app-main/planet-app-main/Planet/src/app/(tabs)/home.tsx
planet-app-main/planet-app-main/Planet/src/app/+html.tsx
planet-app-main/planet-app-main/Planet/src/global.css
planet-app-main/planet-app-main/Planet/src/app/recharge.tsx
```

### 7.1 首页下拉刷新

问题：

- Android WebView 的 `pullToRefreshEnabled` 只能识别 WebView 自身滚动。
- XQ 页面使用内部 React Native Web `ScrollView`，因此原生下拉刷新不会触发。
- iOS WebClip 也没有原生下拉刷新控件。

修改后：

- XQ 首页在滚动位置为顶部时识别下拉手势。
- 下拉过程中显示“下拉刷新”。
- 达到阈值后显示“松开刷新”。
- 松手后显示“正在刷新”。
- 同时重新请求用户资产和市场行情。
- 刷新过程中防止重复触发。

### 7.2 禁止双指缩放

修改内容：

- viewport 增加：
  - `minimum-scale=1`
  - `maximum-scale=1`
  - `user-scalable=no`
  - `viewport-fit=cover`
- 全局 CSS 使用：

```css
touch-action: pan-x pan-y;
```

效果：

- Android APK 内不能双指放大页面。
- iOS WebClip 内不能双指放大页面。
- 正常上下滚动和首页下拉刷新继续可用。

### 7.3 充值等待动画与防重复提交

问题：

- 点击“确认充值”后，创建订单及跳转支付页面约需一秒。
- 等待期间用户可能重复点击并创建多笔订单。

修改后：

- 使用同步 `submitLockRef` 锁定提交，避免快速连续点击穿透 React 状态更新。
- 提交按钮立即禁用。
- 按钮显示加载动画和“正在创建订单…”。
- 页面显示半透明遮罩。
- 遮罩显示：

```text
正在跳转支付页面
订单创建中，请勿重复操作
```

- 支付页面打开或请求失败后自动解除锁定。
- 失败时继续显示原有错误提示。

---

## 8. 构建验证结果

### XQIM H5

执行：

```bash
npm ci
npm run build
```

结果：

- Vite 构建成功。
- 88 个模块转换成功。
- 私聊图片预览与动态视口代码已进入 `dist/`。

依赖审计：

```text
1 high
1 critical
```

不要直接执行 `npm audit fix --force`，应单独评估升级兼容性。

### XQ H5

执行：

```bash
npx tsc --noEmit
EXPO_PUBLIC_API_BASE_URL=https://uuyict.cn \
  npx expo export --platform web --clear
```

结果：

- TypeScript 检查通过。
- Expo Web 静态导出成功。
- 16 条静态路由生成成功。
- 产物位于 `Planet/dist/`。

依赖审计：

```text
8 moderate
14 high
```

不要直接执行破坏性依赖强制升级。

### XQ API

执行过：

```bash
go test ./...
```

结果：

- 项目编译成功。
- 无数据库依赖的包测试通过。
- 三个充值回调集成测试因本地 MySQL root 密码不匹配失败：
  - `TestRechargeNotify_Success`
  - `TestRechargeNotify_Idempotent`
  - `TestRechargeNotify_BadSignature`

这不是编译错误。生产发布前应在测试数据库中重新执行上述集成测试。

### XQIM 壳

- `app.json` JSON 语法校验通过。
- 本机未安装该项目的完整 `node_modules`，因此尚未完成 Expo 配置插件解析和 EAS 构建验证。

### 尚需验证

- `im-admin` 正式构建。
- `im-server` 启动与接口回归。
- XQIM 新版 APK 的 EAS Build。

---

## 9. 最终需要重新构建和部署的项目

### 9.1 XQ API

构建：

```bash
cd planet-app-main/planet-app-main/api
go mod download
go mod verify
go test ./...
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags='-s -w' \
  -o planet-api ./api.go
```

生产部署：

```bash
sudo install -o planet -g planet -m 755 \
  /home/deploy/planet-api.new \
  /opt/planet/api/planet-api
sudo systemctl restart planet-api
sudo systemctl status planet-api --no-pager
```

### 9.2 XQIM Server

```bash
sudo rsync -a \
  /home/deploy/im-server-release/src/ \
  /opt/im-server/src/

sudo chown -R deploy:deploy /opt/im-server
sudo systemctl restart im-server
sudo systemctl status im-server --no-pager
curl -fsS http://127.0.0.1:3002/api/health
```

如果依赖文件发生变化，再执行：

```bash
cd /opt/im-server
npm ci --omit=dev
```

### 9.3 XQIM Admin

构建：

```bash
cd planet-im-main/planet-im-main/im-admin
npm ci
VITE_API_BASE='' VITE_WS_BASE='' npm run build
```

部署 `dist/`：

```bash
sudo rsync -a --delete \
  /home/deploy/im-admin-dist/ \
  /var/www/im-admin/
sudo chown -R deploy:www-data /var/www/im-admin
sudo find /var/www/im-admin -type d -exec chmod 755 {} \;
sudo find /var/www/im-admin -type f -exec chmod 644 {} \;
```

### 9.4 XQIM H5

构建：

```bash
cd planet-im-main/planet-im-main/im-h5
npm ci
VITE_API_BASE='' VITE_WS_BASE='' npm run build
```

部署：

```bash
sudo rsync -a --delete \
  /home/deploy/im-h5-dist/ \
  /var/www/im-h5/
sudo chown -R deploy:www-data /var/www/im-h5
sudo find /var/www/im-h5 -type d -exec chmod 755 {} \;
sudo find /var/www/im-h5 -type f -exec chmod 644 {} \;
```

### 9.5 XQ H5

构建：

```bash
cd planet-app-main/planet-app-main/Planet
npm ci
EXPO_PUBLIC_API_BASE_URL=https://uuyict.cn \
  npx expo export --platform web --clear
```

部署 `dist/` 到：

```text
/opt/planet/api/web/
```

部署后修复权限：

```bash
sudo chown -R planet:planet /opt/planet/api/web
sudo find /opt/planet/api/web -type d -exec chmod 755 {} \;
sudo find /opt/planet/api/web -type f -exec chmod 644 {} \;
```

### 9.6 XQIM Android APK

只有以下原生壳配置需要重新构建 APK：

- `softwareKeyboardLayoutMode: resize`
- 非透明 Android 状态栏

构建：

```bash
cd planet-im-main/planet-im-main/xqim-shell
npm ci
npx expo install --check
npx tsc --noEmit

EAS_NO_VCS=1 npx eas-cli@latest build \
  --platform android \
  --profile preview
```

必须继续使用原 XQIM Keystore，否则用户无法覆盖安装。

---

## 10. 不需要重新构建的客户端

### XQ Android APK

不需要重新构建。

今日 XQ 首页、缩放和充值页面修改全部属于远程 H5。部署新的 `Planet/dist/` 后，现有 APK 重新打开页面即可加载。

### XQ iOS WebClip

不需要重新生成 `.mobileconfig`。

WebClip URL 没有变化，只需部署 XQ H5。

### XQIM iOS WebClip

不需要重新生成 `.mobileconfig`。

WebClip URL 没有变化，只需部署 XQIM H5。

### XQIM Android APK

- 复制、撤回、联系人、未读和图片预览等 H5 功能不要求重新构建 APK。
- 安卓键盘原生 `resize` 配置只有重新构建 APK 后才生效。
- 因此可以先部署 H5立即测试，再安排新版 APK 覆盖升级。

---

## 11. 推荐部署顺序

```text
1. 备份 planet_app、im_chat 和当前应用文件
2. 部署并重启 XQ API
3. 部署并重启 XQIM Server
4. 构建部署 XQIM Admin
5. 构建部署 XQIM H5
6. 构建部署 XQ H5
7. 执行接口、聊天、支付和客户端回归测试
8. 构建并发布新版 XQIM APK
```

---

## 12. 上线回归清单

### XQIM

```text
[ ] 用户群聊文本复制
[ ] 用户私聊文本复制
[ ] 管理端群聊和私聊文本复制
[ ] 用户两分钟内撤回私聊消息
[ ] 管理员撤回消息并实时同步
[ ] 联系人最近私信列表
[ ] 联系人 Tab 未读角标
[ ] 进入会话后未读清零
[ ] 联系人私聊图片全屏预览
[ ] 群聊图片全屏预览
[ ] 图片、GIF、WebP、MP4 贴纸上传和发送
[ ] Android 普通键盘输入框不被遮挡
[ ] Android 手写键盘输入框不被遮挡
```

### XQ

```text
[ ] 首页顶部下拉显示刷新提示
[ ] 松手后资产和市场行情更新
[ ] Android 双指不能缩放
[ ] iOS WebClip 双指不能缩放
[ ] 正常上下滚动不受影响
[ ] 点击确认充值立即显示遮罩
[ ] 快速重复点击只创建一笔订单
[ ] 正常跳转 epusdt 支付页面
[ ] 正确签名回调成功入账
[ ] 重复回调不重复入账
[ ] 首次充值奖励只发放一次
[ ] 邀请奖励条件正确
```

---

## 13. 文件变更汇总

```text
planet-im-main/planet-im-main/im-admin/src/utils/clipboard.js
planet-im-main/planet-im-main/im-admin/src/utils/api.js
planet-im-main/planet-im-main/im-admin/src/views/AdminChatRoom.vue
planet-im-main/planet-im-main/im-admin/src/views/UserChat.vue
planet-im-main/planet-im-main/im-admin/src/views/Stickers.vue

planet-im-main/planet-im-main/im-h5/src/utils/clipboard.js
planet-im-main/planet-im-main/im-h5/src/views/ChatRoom.vue
planet-im-main/planet-im-main/im-h5/src/views/PrivateChat.vue
planet-im-main/planet-im-main/im-h5/src/views/Contacts.vue
planet-im-main/planet-im-main/im-h5/src/views/TabLayout.vue
planet-im-main/planet-im-main/im-h5/src/main.js
planet-im-main/planet-im-main/im-h5/src/assets/style.css

planet-im-main/planet-im-main/im-server/src/routes/admin.js
planet-im-main/planet-im-main/im-server/src/routes/private.js
planet-im-main/planet-im-main/xqim-shell/app.json

planet-app-main/planet-app-main/api/internal/logic/rechargenotifylogic.go
planet-app-main/planet-app-main/Planet/src/app/(tabs)/home.tsx
planet-app-main/planet-app-main/Planet/src/app/+html.tsx
planet-app-main/planet-app-main/Planet/src/global.css
planet-app-main/planet-app-main/Planet/src/app/recharge.tsx
```

