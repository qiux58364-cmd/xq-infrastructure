# Planet 双服务器生产部署执行手册

> **已归档，禁止直接用于重新部署。** 本文包含已经废弃的 PM2、SysV stunnel、六域名、Capacitor APK 与 `itms-services` 流程。  
> 当前生产环境和从零重建请使用 [`FINAL_PRODUCTION_DEPLOYMENT_RUNBOOK.md`](./FINAL_PRODUCTION_DEPLOYMENT_RUNBOOK.md)。

本文档用于部署以下组件：

- Planet 用户端、API、管理后台、epusdt。
- Planet IM 用户端、Node.js 服务端、管理后台。
- Planet 与 Planet IM 两个 Android APK 下载页。

目标规模为约 100–1000 人同时在线。方案使用两台 Ubuntu 服务器，但不提供双机高可用；任意一台故障都会影响服务。

## 1. 服务器与域名

### 1.1 服务器用途

| 服务器 | 建议配置 | 作用 |
| --- | --- | --- |
| 应用服务器 A | 4 核、8 GB、100 GB SSD、5–10 Mbps 起步 | Nginx、Planet API、Planet Admin、IM Server、epusdt、H5、上传文件、APK |
| 数据服务器 B | 4 核、8 GB、200 GB SSD | MySQL 8.4、Redis 7.2、数据库备份 |

服务器之间必须有云厂商内网。MySQL 和 Redis 只允许应用服务器通过内网访问。

### 1.2 本文使用的变量

执行命令前把以下值替换成实际值：

```bash
DOMAIN_BASE=example.com
APP_PUBLIC_IP=203.0.113.10
APP_PRIVATE_IP=10.0.0.10
DATA_PRIVATE_IP=10.0.0.20
```

域名规划：

```text
app.${DOMAIN_BASE}          Planet H5 与 API
app-admin.${DOMAIN_BASE}    Planet 管理后台
im.${DOMAIN_BASE}           Planet IM H5、API、WebSocket
im-admin.${DOMAIN_BASE}     Planet IM 管理后台
download.${DOMAIN_BASE}     两个 APK 下载页
pay.${DOMAIN_BASE}          epusdt
```

为以上六个域名创建 DNS A 记录，全部指向 `APP_PUBLIC_IP`。确认解析：

```bash
dig +short app.${DOMAIN_BASE}
dig +short im.${DOMAIN_BASE}
dig +short download.${DOMAIN_BASE}
```

## 2. 上线前阻断项

以下问题应在正式开放流量前处理：

1. Planet 配置中存在 MySQL `root/root`、Redis 默认密码和 JWT 占位符。
2. Planet 首次启动会创建开发用户 `13800138000`；管理服务会创建 `admin/admin123`。
3. IM 安装 SQL和部署文档包含默认管理员 `admin/admin123`。
4. IM Android 签名口令已经写入仓库，原签名应视为泄露；发布前生成新密钥。
5. IM 的普通用户鉴权路由中存在 CDN 配置读写接口。修复权限控制前，不应开放生产注册。
6. IM 当前 `capacitor.config.ts` 指向 `http://localhost:5180`，生产 APK 必须改为 HTTPS 域名。
7. 仓库中没有 APK、IPA、IM 签名库或前端 `dist`，必须现场构建。

## 3. 初始化两台服务器

以下命令在两台服务器分别执行：

```bash
sudo apt update
sudo apt -y upgrade
sudo apt install -y ca-certificates curl gnupg unzip rsync ufw fail2ban
sudo timedatectl set-timezone Asia/Shanghai
sudo systemctl enable --now fail2ban
```

创建部署用户：

```bash
sudo adduser deploy
sudo usermod -aG sudo deploy
```

SSH 配置完成并验证新会话可以登录后，关闭密码登录和 root 远程登录：

```text
PasswordAuthentication no
PermitRootLogin no
```

然后执行：

```bash
sudo sshd -t
sudo systemctl reload ssh
```

### 3.1 应用服务器防火墙

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from YOUR_ADMIN_IP to any port 22 proto tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

不要对公网开放 `3002`、`8000`、`8888`、`8889`。

### 3.2 数据服务器防火墙

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from YOUR_ADMIN_IP to any port 22 proto tcp
sudo ufw allow from ${APP_PRIVATE_IP} to any port 3306 proto tcp
sudo ufw allow from ${APP_PRIVATE_IP} to any port 6379 proto tcp
sudo ufw enable
sudo ufw status
```

## 4. 数据服务器部署

### 4.1 安装 Docker

在数据服务器执行：

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker
sudo usermod -aG docker deploy
```

重新登录，使 Docker 用户组生效。

### 4.2 生成密码

```bash
openssl rand -hex 32
openssl rand -hex 32
openssl rand -hex 32
openssl rand -hex 32
```

分别保存为：

```text
MYSQL_ROOT_PASSWORD
PLANET_DB_PASSWORD
IM_DB_PASSWORD
REDIS_PASSWORD
```

密码不要写入 Git、聊天记录或部署文档。

### 4.3 创建 MySQL 与 Redis

```bash
sudo mkdir -p /opt/planet-data
sudo chown deploy:deploy /opt/planet-data
cd /opt/planet-data
```

创建 `.env`：

```dotenv
DATA_PRIVATE_IP=10.0.0.20
MYSQL_ROOT_PASSWORD=替换为强密码
REDIS_PASSWORD=替换为强密码
```

创建 `compose.yaml`：

```yaml
services:
  mysql:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      TZ: Asia/Shanghai
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    ports:
      - "${DATA_PRIVATE_IP}:3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 20

  redis:
    image: redis:7.2-alpine
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes", "--requirepass", "${REDIS_PASSWORD}"]
    ports:
      - "${DATA_PRIVATE_IP}:6379:6379"
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD-SHELL", "redis-cli -a \"$${REDIS_PASSWORD}\" ping"]
      interval: 10s
      timeout: 5s
      retries: 20

volumes:
  mysql-data:
  redis-data:
```

保护配置并启动：

```bash
chmod 600 .env
docker compose up -d
docker compose ps
```

### 4.4 创建数据库与账号

进入 MySQL：

```bash
docker compose exec mysql mysql -uroot -p
```

执行以下 SQL，并替换所有密码与应用服务器内网 IP：

```sql
CREATE DATABASE planet_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE im_chat CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'planet_app'@'10.0.0.10' IDENTIFIED BY 'PLANET_DB_PASSWORD';
GRANT ALL PRIVILEGES ON planet_app.* TO 'planet_app'@'10.0.0.10';

CREATE USER 'im_chat'@'10.0.0.10' IDENTIFIED BY 'IM_DB_PASSWORD';
GRANT ALL PRIVILEGES ON im_chat.* TO 'im_chat'@'10.0.0.10';

CREATE USER 'im_planet_reader'@'10.0.0.10' IDENTIFIED BY 'PLANET_READ_PASSWORD';
GRANT SELECT ON planet_app.users TO 'im_planet_reader'@'10.0.0.10';

FLUSH PRIVILEGES;
```

注意：`planet_app.users` 在 Planet API 首次启动前可能尚未存在。若授权时报错，先完成第 6 节的 Planet API 首次启动，再补执行只读授权。

### 4.5 数据库备份

创建备份目录：

```bash
sudo mkdir -p /var/backups/planet
sudo chown deploy:deploy /var/backups/planet
```

创建 `/opt/planet-data/backup.sh`：

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /opt/planet-data
set -a
source .env
set +a
stamp="$(date +%Y%m%d_%H%M%S)"
docker compose exec -T mysql mysqldump \
  -uroot -p"${MYSQL_ROOT_PASSWORD}" \
  --single-transaction --routines --triggers --databases planet_app im_chat \
  | gzip > "/var/backups/planet/db_${stamp}.sql.gz"
find /var/backups/planet -type f -name 'db_*.sql.gz' -mtime +14 -delete
```

```bash
chmod 700 /opt/planet-data/backup.sh
crontab -e
```

添加：

```cron
15 3 * * * /opt/planet-data/backup.sh >> /var/backups/planet/backup.log 2>&1
```

至少再把备份同步到对象存储或另一台不在同一故障域的服务器，并实际执行一次恢复演练。

## 5. 应用服务器运行环境

### 5.1 安装 Nginx、Certbot、Node.js 和 PM2

```bash
sudo apt install -y nginx certbot python3-certbot-nginx
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g pm2
node --version
npm --version
```

### 5.2 安装 Go

两个 Go 模块的 `go.mod` 要求 Go 1.26.3。使用官方对应版本：

```bash
curl -LO https://go.dev/dl/go1.26.3.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.26.3.linux-amd64.tar.gz
echo 'export PATH=/usr/local/go/bin:$PATH' >> ~/.profile
source ~/.profile
go version
```

若官方尚无该版本，必须先把项目 `go.mod` 调整到实际可用且能通过构建和测试的 Go 版本，不能直接跳过版本检查。

### 5.3 创建目录与运行用户

```bash
sudo adduser --system --group --home /opt/planet planet
sudo addgroup --system www
sudo adduser --system --ingroup www --home /opt/im-server www

sudo mkdir -p \
  /opt/planet/api/etc /opt/planet/api/web \
  /opt/planet/admin/etc /opt/planet/admin/web \
  /opt/im-server \
  /opt/epusdt \
  /var/www/im-h5 \
  /var/www/im-admin \
  /var/www/im-uploads \
  /var/www/download/planet \
  /var/www/download/im

sudo chown -R planet:planet /opt/planet
sudo chown -R www:www /opt/im-server /var/www/im-uploads
sudo chown -R deploy:www-data /var/www/im-h5 /var/www/im-admin /var/www/download
sudo chmod 750 /var/www/im-uploads
```

## 6. 部署 Planet API 与管理后台

假设源码上传到应用服务器 `/home/deploy/source/planet-app-main`。

### 6.1 构建 Planet Web

```bash
cd /home/deploy/source/planet-app-main/Planet
npm ci
EXPO_PUBLIC_API_BASE_URL=https://app.${DOMAIN_BASE} \
  npx expo export --platform web --clear
rsync -a --delete dist/ ../api/web/
```

### 6.2 构建 Go 二进制

```bash
cd /home/deploy/source/planet-app-main/api
go mod download
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o planet-api ./api.go

cd /home/deploy/source/planet-app-main/admin
go mod download
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o planet-admin ./admin.go
```

部署文件：

```bash
sudo rsync -a /home/deploy/source/planet-app-main/api/planet-api /opt/planet/api/
sudo rsync -a --delete /home/deploy/source/planet-app-main/api/web/ /opt/planet/api/web/
sudo rsync -a /home/deploy/source/planet-app-main/admin/planet-admin /opt/planet/admin/
sudo rsync -a --delete /home/deploy/source/planet-app-main/admin/web/ /opt/planet/admin/web/
sudo chown -R planet:planet /opt/planet
```

### 6.3 生产配置

创建 `/opt/planet/api/etc/api-api.yaml`：

```yaml
Name: api-api
Host: 127.0.0.1
Port: 8888
Log:
  Mode: file
  Path: /var/log/planet-api
  Stat: false
MySQL:
  Host: 10.0.0.20
  Port: 3306
  Username: planet_app
  Password: "PLANET_DB_PASSWORD"
  DBName: planet_app
Redis:
  Addr: 10.0.0.20:6379
  Password: "REDIS_PASSWORD"
  DB: 0
Auth:
  AccessSecret: "至少32字节的随机Access密钥"
  AccessExpire: 86400
  RefreshSecret: "另一个至少32字节的随机Refresh密钥"
  RefreshExpire: 604800
WebDir: web
```

创建 `/opt/planet/admin/etc/admin-api.yaml`，数据库和 Redis 部分保持一致，使用独立的管理端 JWT 密钥：

```yaml
Name: admin-api
Host: 127.0.0.1
Port: 8889
Log:
  Mode: file
  Path: /var/log/planet-admin
  Stat: false
MySQL:
  Host: 10.0.0.20
  Port: 3306
  Username: planet_app
  Password: "PLANET_DB_PASSWORD"
  DBName: planet_app
Redis:
  Addr: 10.0.0.20:6379
  Password: "REDIS_PASSWORD"
  DB: 0
Auth:
  AccessSecret: "独立的至少32字节管理端密钥"
  AccessExpire: 86400
WebDir: web
```

```bash
sudo mkdir -p /var/log/planet-api /var/log/planet-admin
sudo chown -R planet:planet /var/log/planet-api /var/log/planet-admin
sudo chmod 600 /opt/planet/api/etc/api-api.yaml /opt/planet/admin/etc/admin-api.yaml
```

### 6.4 systemd 服务

创建 `/etc/systemd/system/planet-api.service`：

```ini
[Unit]
Description=Planet API
After=network-online.target
Wants=network-online.target

[Service]
User=planet
Group=planet
WorkingDirectory=/opt/planet/api
ExecStart=/opt/planet/api/planet-api -f /opt/planet/api/etc/api-api.yaml
Restart=always
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

创建 `/etc/systemd/system/planet-admin.service`：

```ini
[Unit]
Description=Planet Admin
After=network-online.target planet-api.service
Wants=network-online.target

[Service]
User=planet
Group=planet
WorkingDirectory=/opt/planet/admin
ExecStart=/opt/planet/admin/planet-admin -f /opt/planet/admin/etc/admin-api.yaml
Restart=always
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

启动：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now planet-api planet-admin
sudo systemctl status planet-api planet-admin
curl -fsS http://127.0.0.1:8888/v1/time
curl -I http://127.0.0.1:8889/
```

首次启动后，立即删除开发种子用户并修改默认管理员。执行前先确认没有真实数据关联：

```sql
DELETE FROM users WHERE phone = '13800138000' AND nickname = 'dev';
```

## 7. 部署 Planet IM

假设源码位于 `/home/deploy/source/planet-im-main`。

### 7.1 IM 后端配置

```bash
sudo rsync -a --delete \
  --exclude node_modules \
  /home/deploy/source/planet-im-main/im-server/ /opt/im-server/
cd /opt/im-server
sudo npm ci --omit=dev
```

创建 `/opt/im-server/.env`：

```dotenv
NODE_ENV=production
PORT=3002

DB_HOST=10.0.0.20
DB_PORT=3306
DB_USER=im_chat
DB_PASSWORD=IM_DB_PASSWORD
DB_NAME=im_chat

PLANET_DB_HOST=10.0.0.20
PLANET_DB_PORT=3306
PLANET_DB_USER=im_planet_reader
PLANET_DB_PASS=PLANET_READ_PASSWORD
PLANET_DB_NAME=planet_app

JWT_SECRET=至少32字节的随机用户端密钥
ADMIN_JWT_SECRET=独立的至少32字节管理端密钥
CORS_ORIGIN=https://im.example.com,https://im-admin.example.com
UPLOAD_DIR=/var/www/im-uploads
```

把 `example.com` 替换为 `DOMAIN_BASE`：

```bash
sudo chown -R www:www /opt/im-server /var/www/im-uploads
sudo chmod 600 /opt/im-server/.env
```

从 `/opt/im-server` 启动 PM2，确保 dotenv 能找到当前目录的 `.env`：

```bash
cd /opt/im-server
sudo pm2 start ecosystem.config.cjs
sudo pm2 save
sudo pm2 startup systemd -u root --hp /root
sudo systemctl enable pm2-root
curl -fsS http://127.0.0.1:3002/api/health
```

检查日志：

```bash
sudo pm2 status
sudo pm2 logs im-server --lines 100
```

IM 表会在首次启动时自动创建。创建管理员后必须立即改成强密码；不要导入带有 `admin/admin123` 的公开种子 SQL。

### 7.2 构建 IM H5 与管理后台

```bash
cd /home/deploy/source/planet-im-main/im-h5
npm ci
VITE_API_BASE='' VITE_WS_BASE='' npm run build
sudo rsync -a --delete dist/ /var/www/im-h5/

cd /home/deploy/source/planet-im-main/im-admin
npm ci
VITE_API_BASE='' VITE_WS_BASE='' npm run build
sudo rsync -a --delete dist/ /var/www/im-admin/

sudo chown -R deploy:www-data /var/www/im-h5 /var/www/im-admin
sudo find /var/www/im-h5 /var/www/im-admin -type d -exec chmod 755 {} \;
sudo find /var/www/im-h5 /var/www/im-admin -type f -exec chmod 644 {} \;
```

## 8. 部署 epusdt

在应用服务器安装 Docker，然后创建 `/opt/epusdt/.env`。不要直接沿用仓库里的默认 PID、Token 或回调 URL。

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker
```

创建 `/opt/epusdt/compose.yaml`：

```yaml
services:
  epusdt:
    image: gmwallet/epusdt:latest
    restart: unless-stopped
    env_file: .env
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - epusdt-data:/app/runtime

volumes:
  epusdt-data:
```

完成 epusdt 自身商户初始化后，在 Planet 管理后台同步修改：

```text
epusdt_endpoint     http://127.0.0.1:8000
epusdt_pid          实际商户PID
epusdt_api_token    实际API Token
epusdt_notify_url   https://app.${DOMAIN_BASE}/v1/recharge/notify
epusdt_redirect_url https://app.${DOMAIN_BASE}/
```

测试充值回调前，确认回调签名、金额、订单状态和重复通知的幂等处理。

## 9. Nginx

Nginx 是必需组件，负责：

- 六个域名的 HTTPS。
- Planet 与 IM 的反向代理。
- Socket.io WebSocket 升级。
- H5、上传图片、APK 的静态文件服务。
- 下载 MIME、缓存、请求体大小与访问日志。

### 9.1 申请证书

确认 DNS 已生效并且 80 端口可访问。先停止 Nginx，再用 standalone 一次申请六个域名的 SAN 证书：

```bash
sudo systemctl stop nginx
sudo certbot certonly --standalone \
  -d app.${DOMAIN_BASE} \
  -d app-admin.${DOMAIN_BASE} \
  -d im.${DOMAIN_BASE} \
  -d im-admin.${DOMAIN_BASE} \
  -d download.${DOMAIN_BASE} \
  -d pay.${DOMAIN_BASE}
sudo systemctl start nginx
```

证书目录默认是：

```text
/etc/letsencrypt/live/app.${DOMAIN_BASE}/fullchain.pem
/etc/letsencrypt/live/app.${DOMAIN_BASE}/privkey.pem
```

测试自动续期：

```bash
sudo certbot renew --dry-run
```

### 9.2 生产配置

创建 `/etc/nginx/conf.d/00-websocket.conf`：

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}
```

为以下域名建立独立 server 块：

#### Planet 用户端

```nginx
server {
    listen 80;
    server_name app.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name app.example.com;
    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    client_max_body_size 20m;
    location / {
        proxy_pass http://127.0.0.1:8888;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### Planet 管理后台

```nginx
server {
    listen 80;
    server_name app-admin.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name app-admin.example.com;
    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8889;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

建议在管理后台 server 块中加入固定 IP 白名单：

```nginx
allow YOUR_ADMIN_IP;
deny all;
```

#### IM 用户端

```nginx
server {
    listen 80;
    server_name im.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name im.example.com;
    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    root /var/www/im-h5;
    index index.html;
    client_max_body_size 20m;

    location /api/ {
        proxy_pass http://127.0.0.1:3002;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ws/ {
        proxy_pass http://127.0.0.1:3002;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_read_timeout 86400;
        proxy_send_timeout 86400;
    }

    location /uploads/im/ {
        alias /var/www/im-uploads/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location /assets/ {
        try_files $uri =404;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache";
    }
}
```

#### IM 管理后台

复制 IM 用户端 server 块并做以下修改：

```text
server_name im-admin.example.com
root /var/www/im-admin
```

同时保留 `/api/`、`/ws/`、`/uploads/im/` 三个 location，并增加管理 IP 白名单。

#### APK 下载域名

```nginx
server {
    listen 80;
    server_name download.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name download.example.com;
    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    root /var/www/download;

    types {
        text/html html;
        application/vnd.android.package-archive apk;
        application/xml plist;
        image/png png;
    }

    location ~* \.apk$ {
        add_header Content-Disposition 'attachment';
        add_header Cache-Control 'public, max-age=3600';
        try_files $uri =404;
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

#### epusdt 域名

```nginx
server {
    listen 80;
    server_name pay.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name pay.example.com;
    ssl_certificate /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

把所有 `example.com` 替换为实际 `DOMAIN_BASE`，然后检查并加载：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 10. 构建两个 APK

APK 建议在独立构建机完成，不要在生产服务器安装完整 Android SDK。

### 10.1 Planet APK

```bash
cd planet-app-main/Planet
npm ci
npm install -g eas-cli
eas login
EXPO_PUBLIC_API_BASE_URL=https://app.${DOMAIN_BASE} \
  eas build --platform android --profile preview
```

`preview` 产物为可直接下载的 APK。保存 EAS 提供的签名凭据备份，后续更新必须使用同一签名，并递增 Android `versionCode`。

下载构建产物并重命名：

```text
planet-app.apk -> /var/www/download/planet/app.apk
```

### 10.2 Planet IM APK

先生成新的长期签名密钥：

```bash
keytool -genkeypair -v \
  -keystore planet-im-production.jks \
  -alias planetim \
  -keyalg RSA -keysize 4096 -validity 10000
```

把密钥放入安全的构建机密钥目录，不要提交到 Git。将 `android/app/build.gradle` 中的签名信息改为从环境变量读取，禁止继续使用仓库中的公开口令。

将 `im-h5/capacitor.config.ts` 修改为：

```typescript
server: {
  url: 'https://im.example.com',
  cleartext: false
}
```

并关闭 Android 的 `allowMixedContent`。然后执行：

```bash
cd planet-im-main/im-h5
npm ci
npm run build
npx cap sync android
cd android
./gradlew clean assembleRelease
```

输出：

```text
app/build/outputs/apk/release/app-release.apk
```

复制为：

```text
/var/www/download/im/app.apk
```

### 10.3 APK 下载页

上传两个安装页：

```bash
sudo rsync -a app-install/install/ /var/www/download/planet/
sudo rsync -a im-install/install/ /var/www/download/im/
sudo cp planet-app.apk /var/www/download/planet/app.apk
sudo cp planet-im.apk /var/www/download/im/app.apk
sudo chown -R deploy:www-data /var/www/download
sudo find /var/www/download -type d -exec chmod 755 {} \;
sudo find /var/www/download -type f -exec chmod 644 {} \;
```

下载地址：

```text
https://download.${DOMAIN_BASE}/planet/
https://download.${DOMAIN_BASE}/planet/app.apk
https://download.${DOMAIN_BASE}/im/
https://download.${DOMAIN_BASE}/im/app.apk
```

Android 浏览器需要允许“安装未知来源应用”。覆盖升级要求签名不变且 `versionCode` 增大。

## 11. 上线验收

### 11.1 基础检查

```bash
curl -fsS https://app.${DOMAIN_BASE}/v1/time
curl -I https://app-admin.${DOMAIN_BASE}/
curl -fsS https://im.${DOMAIN_BASE}/api/health
curl -I https://im-admin.${DOMAIN_BASE}/
curl -I https://download.${DOMAIN_BASE}/planet/app.apk
curl -I https://download.${DOMAIN_BASE}/im/app.apk
```

APK 响应至少应满足：

```text
HTTP/2 200
Content-Type: application/vnd.android.package-archive
```

### 11.2 业务验收

- Planet 注册、登录、验证码、刷新 Token 正常。
- Planet 充值订单、epusdt 回调签名、重复回调幂等正常。
- Planet 提现和管理审核正常。
- IM 用户注册、登录、Planet 账号绑定审核正常。
- 两个浏览器同时登录，群聊和私聊即时到达。
- 上传图片后能访问 `/uploads/im/YYYYMMDD/文件名`。
- IM 管理后台不能被普通用户 Token 调用管理接口。
- 两个 APK 均能安装、登录、连接 HTTPS 与 WebSocket。
- 用上一版本 APK 验证覆盖升级，不允许只测试全新安装。

### 11.3 运维检查

```bash
sudo systemctl status planet-api planet-admin nginx
sudo pm2 status
sudo journalctl -u planet-api -n 100 --no-pager
sudo journalctl -u planet-admin -n 100 --no-pager
sudo tail -n 100 /var/log/nginx/error.log
```

在数据服务器：

```bash
cd /opt/planet-data
docker compose ps
./backup.sh
gzip -t /var/backups/planet/db_*.sql.gz
```

## 12. 发布与回滚

每次发布前：

1. 备份数据库。
2. 保留上一版 Go 二进制、Node.js 目录、H5 `dist` 和 APK。
3. 先部署后端，再部署静态前端，最后发布 APK。
4. 执行 Nginx 配置测试和业务冒烟测试。

Go 服务回滚：

```bash
sudo systemctl stop planet-api
sudo cp /opt/releases/上一版本/planet-api /opt/planet/api/planet-api
sudo systemctl start planet-api
```

IM 服务回滚：

```bash
sudo pm2 stop im-server
sudo rsync -a --delete /opt/releases/上一版本/im-server/ /opt/im-server/
cd /opt/im-server
sudo npm ci --omit=dev
sudo pm2 restart im-server
```

前端回滚使用 `rsync --delete` 恢复上一版目录。数据库结构由程序自动迁移，回滚前必须确认旧版本是否兼容新表结构。

## 13. 后续扩容

出现以下情况时升级为高可用：

- 应用服务器 CPU 持续超过 60%。
- IM WebSocket 并发或文件流量明显增加。
- APK 下载占满公网带宽。
- 业务要求单机维护时不停服。

扩容顺序：

1. APK 与上传文件迁移到对象存储和 CDN。
2. 增加第二台应用服务器和负载均衡。
3. Socket.io 使用 Redis Adapter，并处理验证码等进程内状态。
4. MySQL 增加主从、自动备份和故障切换。
5. Redis 使用主从/Sentinel 或云托管服务。
