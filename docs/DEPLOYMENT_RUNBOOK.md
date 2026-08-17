# XQ / XQIM 双服务器生产部署与重建手册

> 文档状态：最终生产版  
> 整理日期：2026-08-15  
> 适用范围：从零重建、版本升级、故障恢复和安全加固  
> 本文档取代旧版 `PRODUCTION_DEPLOYMENT_RUNBOOK.md` 中的 PM2、SysV stunnel、六域名、Capacitor APK 和 `itms-services` 方案。

## 1. 最终结论

生产环境使用两台 Ubuntu 24.04 LTS 服务器：

- 应用服务器：Nginx、XQ API、XQ 管理后台、XQIM 服务端、XQ/XQIM H5、下载站、GMPay/epusdt。
- 数据服务器：MySQL 8.4、Redis 7.2、数据库备份。
- 两台服务器没有可用私网，数据库流量通过 stunnel 双向 TLS 隧道传输。
- Android 使用 Expo/React Native WebView 壳 APK，业务页面从远程 H5 加载。
- iOS 面向所有用户时使用 WebClip `.mobileconfig`，不是公开分发 IPA。
- 所有长期运行的非容器服务均由原生 systemd 管理，不使用 PM2。

这套方案适合当前约 100–1000 人的初期规模，但不是高可用架构；任何一台服务器故障都会影响业务。

---

## 2. 当前生产资源

### 2.1 服务器

| 角色 | 当前主机 | 当前公网 IP | SSH 端口 | 日常用户 |
| --- | --- | --- | --- | --- |
| 应用服务器 | `V20260811048582-001` | `198.200.39.151` | `22714` | `deploy` |
| 数据服务器 | `V20260813106780-001` | `198.2.237.97` | `40661` | 当前为 `root` |

重新部署时先设置变量，后续命令用变量代替固定 IP：

```bash
APP_PUBLIC_IP=198.200.39.151
DATA_PUBLIC_IP=198.2.237.97
APP_SSH_PORT=22714
DATA_SSH_PORT=40661
```

### 2.2 域名

四条 A 记录全部指向应用服务器：

| 域名 | 用途 |
| --- | --- |
| `uuyict.cn` | XQ 用户 H5 与 `/v1/` API |
| `ndgtin.cn` | XQIM H5、`/api/`、`/ws/`、上传文件 |
| `999901.cc` | Android APK 与 iOS WebClip 下载页 |
| `agbcqu.cn` | GMPay/epusdt 支付页面 |

临时管理后台：

```text
https://198.200.39.151:8443  XQ 管理后台
https://198.200.39.151:8444  XQIM 管理后台
```

### 2.3 端口矩阵

| 服务器 | 监听地址 | 端口 | 服务 |
| --- | --- | --- | --- |
| 数据 | `0.0.0.0` | `40661` | SSH |
| 数据 | `127.0.0.1` | `3306` | MySQL |
| 数据 | `127.0.0.1` | `6379` | Redis |
| 数据 | 数据公网 IP | `13306` | stunnel → MySQL |
| 数据 | 数据公网 IP | `16379` | stunnel → Redis |
| 应用 | `0.0.0.0` | `22714` | SSH |
| 应用 | `127.0.0.1` | `3306` | stunnel MySQL 客户端 |
| 应用 | `127.0.0.1` | `6379` | stunnel Redis 客户端 |
| 应用 | `127.0.0.1` | `8888` | XQ API/H5 |
| 应用 | `127.0.0.1` | `8889` | XQ Admin |
| 应用 | `127.0.0.1` | `3002` | XQIM Server |
| 应用 | `127.0.0.1` | `8000` | epusdt |
| 应用 | `0.0.0.0` | `80/443` | Nginx 公网域名 |
| 应用 | `0.0.0.0` | `8443/8444` | 临时管理入口 |

公网绝不能直接开放 `3306`、`6379`、`8888`、`8889`、`3002`、`8000`。

---

## 3. 源码与生产目录

### 3.1 本地源码

| 组件 | 源码目录 |
| --- | --- |
| XQ 用户 H5 | `planet-app-main/planet-app-main/Planet` |
| XQ WebView 壳 | `planet-app-main/planet-app-main/xq-shell` |
| XQ API | `planet-app-main/planet-app-main/api` |
| XQ Admin | `planet-app-main/planet-app-main/admin` |
| XQIM 用户 H5 | `planet-im-main/planet-im-main/im-h5` |
| XQIM WebView 壳 | `planet-im-main/planet-im-main/xqim-shell` |
| XQIM Server | `planet-im-main/planet-im-main/im-server` |
| XQIM Admin | `planet-im-main/planet-im-main/im-admin` |
| XQ 下载页模板 | `app-install/install` |
| XQIM 下载页模板 | `im-install/install` |
| stunnel 证书备份 | `stunnel-deploy` |

不要混淆：

- `Planet` 负责 XQ 业务 H5；`xq-shell` 只负责 APK WebView 壳。
- `im-h5` 负责 XQIM 业务 H5；`xqim-shell` 只负责 APK WebView 壳。
- 工作区根目录的另一个 `xqim-shell` 是外部完整 RN 客户端，不是当前生产壳。
- `im-h5/android` 与 Capacitor 配置属于旧方案，不再用于生产 APK。

最终包名：

```text
XQ    com.xquser.xq
XQIM  com.xquser.xqim
```

### 3.2 应用服务器目录

```text
/opt/planet/api/
  planet-api
  etc/api-api-prod.yaml
  web/

/opt/planet/admin/
  planet-admin
  etc/admin-api-prod.yaml
  web/

/opt/im-server/
  src/
  package.json
  package-lock.json
  node_modules/
  .env

/opt/epusdt/
  compose.yaml
  data/

/var/www/im-h5/
/var/www/im-admin/
/var/www/im-uploads/
/var/www/download/planet/
/var/www/download/im/

/home/deploy/app-db-secrets.env
```

### 3.3 数据服务器目录

```text
/opt/planet-data/
  compose.yaml
  .env
  secrets/
  mysql-conf/production.cnf
  backup.sh

/var/backups/planet/

/etc/stunnel/
  ca.crt
  data-stunnel.pem
  planet-db.conf
```

---

## 4. 部署前准备

### 4.1 必备资料

重新部署前确认已备份：

- 四个域名的 DNS 管理权限。
- 两台服务器 SSH 密钥。
- MySQL、Redis、JWT、GMPay 的全部密钥。
- stunnel CA、服务端证书、客户端证书。
- 两个 Android EAS Keystore。
- GMPay `/opt/epusdt/data/`。
- 最近一份数据库备份。
- 最新 APK、WebClip 和应用图标。

严禁把真实密码、JWT、Keystore 或私钥写入 Git。

### 4.2 通用系统初始化

两台服务器执行：

```bash
sudo apt update
sudo apt -y upgrade
sudo apt install -y \
  ca-certificates curl gnupg unzip rsync \
  ufw fail2ban openssl stunnel4

sudo timedatectl set-timezone Asia/Shanghai
sudo systemctl enable --now fail2ban
```

建议增加 4 GB swap：

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

创建应用服务器部署用户：

```bash
sudo adduser deploy
sudo usermod -aG sudo deploy
```

SSH 密钥登录验证成功后，建议设置：

```text
PasswordAuthentication no
PermitRootLogin no
```

修改后先检查，保持当前 SSH 会话不要退出：

```bash
sudo sshd -t
sudo systemctl is-active ssh.service ssh.socket
```

如果 `ssh.service` 为 active，执行 `sudo systemctl reload ssh.service`；如果系统使用 `ssh.socket`，先确认 socket 的 `ListenStream` 与自定义 SSH 端口一致，再重启 socket。必须使用第二个终端成功登录后，才能退出当前会话或重启服务器。

---

## 5. 数据服务器部署

### 5.1 防火墙与云安全组

UFW：

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 40661/tcp comment 'SSH'
sudo ufw allow from 198.200.39.151 to any port 13306 proto tcp comment 'MySQL TLS'
sudo ufw allow from 198.200.39.151 to any port 16379 proto tcp comment 'Redis TLS'
sudo ufw --force enable
sudo ufw status verbose
```

云安全组执行相同限制：

- `40661/tcp`：只允许管理 IP。
- `13306/tcp`、`16379/tcp`：只允许应用服务器公网 IP。
- 不开放 `3306`、`6379`、`80`、`443`。

### 5.2 安装 Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker
```

系统参数：

```bash
cat <<'EOF' | sudo tee /etc/sysctl.d/99-planet-data.conf
vm.overcommit_memory=1
vm.swappiness=10
EOF

sudo sysctl --system
```

### 5.3 创建目录和秘密文件

```bash
sudo install -d -m 700 /opt/planet-data/secrets
sudo install -d -m 755 /opt/planet-data/mysql-conf
cd /opt/planet-data
```

生成并保存五个不同的强密码：

```bash
openssl rand -hex 32
```

变量名：

```text
MYSQL_ROOT_PASSWORD
PLANET_DB_PASSWORD
IM_DB_PASSWORD
PLANET_READ_PASSWORD
REDIS_PASSWORD
```

创建 `/opt/planet-data/.env`：

```dotenv
PLANET_DB_PASSWORD=<强密码>
IM_DB_PASSWORD=<强密码>
PLANET_READ_PASSWORD=<强密码>
```

创建秘密文件：

```bash
printf '%s' '<MYSQL_ROOT_PASSWORD>' \
  | sudo tee /opt/planet-data/secrets/mysql_root_password >/dev/null

printf '%s' '<REDIS_PASSWORD>' \
  | sudo tee /opt/planet-data/secrets/redis_password >/dev/null

sudo chmod 600 /opt/planet-data/.env /opt/planet-data/secrets/*
```

### 5.4 MySQL 配置

创建 `/opt/planet-data/mysql-conf/production.cnf`：

```ini
[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci
default-time-zone=+08:00
max_connections=300
innodb_buffer_pool_size=8G
innodb_redo_log_capacity=2G
slow_query_log=ON
long_query_time=2
```

如果数据服务器内存小于 16 GB，应把 `innodb_buffer_pool_size` 调低到物理内存的约 50%。

```bash
sudo chmod 644 /opt/planet-data/mysql-conf/production.cnf
```

### 5.5 Docker Compose

创建 `/opt/planet-data/compose.yaml`：

```yaml
services:
  mysql:
    image: mysql:8.4
    container_name: planet-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/mysql_root_password
      TZ: Asia/Shanghai
    ports:
      - "127.0.0.1:3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
      - ./mysql-conf/production.cnf:/etc/mysql/conf.d/production.cnf:ro
    secrets:
      - mysql_root_password
    healthcheck:
      test:
        - CMD-SHELL
        - mysqladmin ping -h 127.0.0.1 -uroot --password="$$(cat /run/secrets/mysql_root_password)"
      interval: 10s
      timeout: 5s
      retries: 30

  redis:
    image: redis:7.2-alpine
    container_name: planet-redis
    restart: unless-stopped
    ports:
      - "127.0.0.1:6379:6379"
    command:
      - /bin/sh
      - -c
      - exec redis-server --appendonly yes --requirepass "$$(cat /run/secrets/redis_password)"
    volumes:
      - redis-data:/data
    secrets:
      - redis_password
    healthcheck:
      test:
        - CMD-SHELL
        - redis-cli -a "$$(cat /run/secrets/redis_password)" ping
      interval: 10s
      timeout: 5s
      retries: 30

secrets:
  mysql_root_password:
    file: ./secrets/mysql_root_password
  redis_password:
    file: ./secrets/redis_password

volumes:
  mysql-data:
  redis-data:
```

启动：

```bash
cd /opt/planet-data
sudo docker compose up -d
sudo docker compose ps
```

健康检查：

```bash
sudo docker exec planet-mysql sh -c \
  'mysqladmin ping -uroot --password="$(cat /run/secrets/mysql_root_password)"'

sudo docker exec planet-redis sh -c \
  'redis-cli -a "$(cat /run/secrets/redis_password)" ping'
```

### 5.6 创建数据库与最小权限用户

先获取 Docker 网络网关：

```bash
sudo docker inspect planet-mysql \
  --format '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}'
```

当前生产环境为 `172.18.0.1`。重建后可能变化，必须动态使用实际结果。

```bash
set -a
. /opt/planet-data/.env
set +a
DB_GATEWAY="$(
  sudo docker inspect planet-mysql \
    --format '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}'
)"
test -n "${DB_GATEWAY}" || {
  echo '无法获取 Docker 网关'
  exit 1
}
printf '数据库连接来源网关：%s\n' "${DB_GATEWAY}"
```

```bash
sudo docker exec -i planet-mysql sh -c \
  'mysql -uroot --password="$(cat /run/secrets/mysql_root_password)"' <<SQL
CREATE DATABASE IF NOT EXISTS planet_app
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE IF NOT EXISTS im_chat
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'planet_app'@'${DB_GATEWAY}'
  IDENTIFIED BY '${PLANET_DB_PASSWORD}';
ALTER USER 'planet_app'@'${DB_GATEWAY}'
  IDENTIFIED BY '${PLANET_DB_PASSWORD}';
GRANT ALL PRIVILEGES ON planet_app.* TO 'planet_app'@'${DB_GATEWAY}';

CREATE USER IF NOT EXISTS 'im_chat'@'${DB_GATEWAY}'
  IDENTIFIED BY '${IM_DB_PASSWORD}';
ALTER USER 'im_chat'@'${DB_GATEWAY}'
  IDENTIFIED BY '${IM_DB_PASSWORD}';
GRANT ALL PRIVILEGES ON im_chat.* TO 'im_chat'@'${DB_GATEWAY}';

CREATE USER IF NOT EXISTS 'im_planet_reader'@'${DB_GATEWAY}'
  IDENTIFIED BY '${PLANET_READ_PASSWORD}';
ALTER USER 'im_planet_reader'@'${DB_GATEWAY}'
  IDENTIFIED BY '${PLANET_READ_PASSWORD}';
GRANT SELECT ON planet_app.* TO 'im_planet_reader'@'${DB_GATEWAY}';

FLUSH PRIVILEGES;
SQL
```

Planet API 首次启动并创建表后，再确认只读账号可以读取 `planet_app.users`。

### 5.7 stunnel 证书

优先恢复已加密备份的：

```text
stunnel-deploy/ca.crt
stunnel-deploy/data-stunnel.pem
stunnel-deploy/app-stunnel.pem
```

如必须重新生成：

```bash
umask 077
mkdir -p ~/stunnel-pki
cd ~/stunnel-pki

openssl genrsa -out ca.key 4096
openssl req -x509 -new -sha256 -days 3650 \
  -key ca.key -out ca.crt \
  -subj '/CN=Planet Tunnel CA'

openssl genrsa -out data.key 3072
openssl req -new -key data.key -out data.csr \
  -subj '/CN=planet-data'
printf 'subjectAltName=IP:198.2.237.97\nextendedKeyUsage=serverAuth\n' > data.ext
openssl x509 -req -sha256 -days 825 \
  -in data.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out data.crt -extfile data.ext
cat data.key data.crt > data-stunnel.pem

openssl genrsa -out app.key 3072
openssl req -new -key app.key -out app.csr \
  -subj '/CN=planet-app'
printf 'subjectAltName=DNS:planet-app\nextendedKeyUsage=clientAuth\n' > app.ext
openssl x509 -req -sha256 -days 825 \
  -in app.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out app.crt -extfile app.ext
cat app.key app.crt > app-stunnel.pem
chmod 600 *.key *.pem
```

把 `app-stunnel.pem` 和 `ca.crt` 安全传输到应用服务器。CA 私钥只保存在离线加密备份中。

### 5.8 stunnel 服务端

```bash
sudo install -m 600 data-stunnel.pem /etc/stunnel/data-stunnel.pem
sudo install -m 644 ca.crt /etc/stunnel/ca.crt
```

创建 `/etc/stunnel/planet-db.conf`：

```ini
foreground = yes
setuid = stunnel4
setgid = stunnel4

cert = /etc/stunnel/data-stunnel.pem
CAfile = /etc/stunnel/ca.crt
verifyChain = yes
checkHost = planet-app
sslVersionMin = TLSv1.2

socket = l:TCP_NODELAY=1
socket = r:TCP_NODELAY=1

[planet-mysql]
accept = 198.2.237.97:13306
connect = 127.0.0.1:3306

[planet-redis]
accept = 198.2.237.97:16379
connect = 127.0.0.1:6379
```

```bash
sudo chmod 600 /etc/stunnel/planet-db.conf
```

创建 `/etc/systemd/system/planet-db-tunnel.service`：

```ini
[Unit]
Description=Planet database TLS tunnels
Wants=network-online.target
After=network-online.target docker.service

[Service]
Type=simple
ExecStart=/usr/bin/stunnel4 /etc/stunnel/planet-db.conf
Restart=always
RestartSec=5
TimeoutStopSec=20
KillSignal=SIGTERM
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl disable --now stunnel4 2>/dev/null || true
sudo systemctl daemon-reload
sudo systemctl enable --now planet-db-tunnel
sudo systemctl status planet-db-tunnel --no-pager
sudo ss -lntp | awk '$4 ~ /:(13306|16379)$/'
```

不要恢复旧的 SysV `stunnel4.service`。

---

## 6. 数据库备份与恢复

### 6.1 数据库备份脚本

```bash
sudo install -d -m 700 /var/backups/planet
```

创建 `/opt/planet-data/backup.sh`：

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

BACKUP_DIR=/var/backups/planet
STAMP="$(date +%Y%m%d_%H%M%S)"
FINAL="${BACKUP_DIR}/planet_${STAMP}.sql.gz"
TEMP="${FINAL}.tmp"

mkdir -p "${BACKUP_DIR}"

docker exec planet-mysql sh -c \
  'exec mysqldump \
    -uroot \
    --password="$(cat /run/secrets/mysql_root_password)" \
    --single-transaction \
    --quick \
    --routines \
    --events \
    --triggers \
    --set-gtid-purged=OFF \
    --databases planet_app im_chat' \
  | gzip -9 > "${TEMP}"

gzip -t "${TEMP}"
mv "${TEMP}" "${FINAL}"
chmod 600 "${FINAL}"

find "${BACKUP_DIR}" \
  -type f -name 'planet_*.sql.gz' -mtime +14 -delete
```

```bash
sudo chmod 700 /opt/planet-data/backup.sh
```

创建 `/etc/systemd/system/planet-db-backup.service`：

```ini
[Unit]
Description=Planet database backup
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
ExecStart=/opt/planet-data/backup.sh
```

创建 `/etc/systemd/system/planet-db-backup.timer`：

```ini
[Unit]
Description=Run Planet database backup every day

[Timer]
OnCalendar=*-*-* 03:15:00
Persistent=true
RandomizedDelaySec=300
Unit=planet-db-backup.service

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now planet-db-backup.timer
sudo systemctl start planet-db-backup.service
sudo systemctl list-timers planet-db-backup.timer --no-pager
sudo sh -c 'gzip -t /var/backups/planet/planet_*.sql.gz'
```

### 6.2 恢复原则

恢复前必须：

1. 停止应用服务器三个业务服务。
2. 备份当前数据库。
3. 先恢复到临时数据库验证表数和关键记录。
4. 确认无误后再恢复正式库。

先执行非破坏性临时库恢复演练：

```bash
LATEST="$(ls -1t /var/backups/planet/planet_*.sql.gz | sed -n '1p')"
gzip -t "${LATEST}"

sudo docker exec -i planet-mysql sh -c \
  'mysql -uroot --password="$(cat /run/secrets/mysql_root_password)"' <<'SQL'
DROP DATABASE IF EXISTS planet_restore_test;
DROP DATABASE IF EXISTS im_restore_test;
CREATE DATABASE planet_restore_test
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE im_restore_test
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
SQL

gzip -dc "${LATEST}" |
  sed \
    -e 's/`planet_app`/`planet_restore_test`/g' \
    -e 's/`im_chat`/`im_restore_test`/g' \
  | sudo docker exec -i planet-mysql sh -c \
      'mysql -uroot --password="$(cat /run/secrets/mysql_root_password)"'
```

核对临时库表数和关键记录后删除临时库。只有灾难恢复时才能覆盖正式库，并必须先在应用服务器停止：

```bash
sudo systemctl stop planet-api planet-admin im-server
```

正式恢复完成后重启并执行完整业务验收。禁止在业务运行期间把备份直接导入正式库。

灾难恢复的正式导入命令如下，仅能在完成临时库验证、业务服务已停止且当前库已再次备份后执行：

```bash
LATEST="$(ls -1t /var/backups/planet/planet_*.sql.gz | sed -n '1p')"
gzip -t "${LATEST}"

sudo docker exec -i planet-mysql sh -c \
  'mysql -uroot --password="$(cat /run/secrets/mysql_root_password)"' <<'SQL'
DROP DATABASE IF EXISTS planet_app;
DROP DATABASE IF EXISTS im_chat;
CREATE DATABASE planet_app
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE im_chat
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
SQL

gzip -dc "${LATEST}" \
  | sudo docker exec -i planet-mysql sh -c \
      'mysql -uroot --password="$(cat /run/secrets/mysql_root_password)"'

DB_GATEWAY="$(
  sudo docker inspect planet-mysql \
    --format '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}'
)"

sudo docker exec -i planet-mysql sh -c \
  'mysql -uroot --password="$(cat /run/secrets/mysql_root_password)"' <<SQL
SELECT table_schema, COUNT(*) AS table_count
FROM information_schema.tables
WHERE table_schema IN ('planet_app', 'im_chat')
GROUP BY table_schema;
SHOW GRANTS FOR 'planet_app'@'${DB_GATEWAY}';
SHOW GRANTS FOR 'im_chat'@'${DB_GATEWAY}';
SHOW GRANTS FOR 'im_planet_reader'@'${DB_GATEWAY}';
SQL
```

核验后在应用服务器启动：

```bash
sudo systemctl start planet-api planet-admin im-server
sudo systemctl --failed --no-pager
```

至少每季度执行一次恢复演练，并把备份同步到对象存储或异地服务器。

---

## 7. 应用服务器部署

### 7.1 防火墙

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22714/tcp comment 'SSH'
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# 当前临时对所有人开放；后续应改成固定 IP 或 VPN。
sudo ufw allow 8443/tcp comment 'Temporary Planet Admin'
sudo ufw allow 8444/tcp comment 'Temporary IM Admin'

sudo ufw --force enable
sudo ufw status verbose
```

云安全组也必须同步。生产安全目标是删除 `8443/8444` 的 `0.0.0.0/0`，改为固定管理 IP 或 WireGuard。

### 7.2 安装运行环境

```bash
sudo apt install -y \
  nginx certbot python3-certbot-nginx \
  apache2-utils default-mysql-client sqlite3

curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs

node --version
npm --version
```

当前环境最初使用 Node.js 20；Node.js 20 已结束常规维护。新部署应优先在构建机验证 Node.js 24 LTS 后使用 24，不要长期新装已 EOL 的 Node.js 20。

Go 二进制建议在 Ubuntu 构建机编译后上传，不要求生产服务器安装 Go。

### 7.3 用户与目录

```bash
sudo adduser \
  --system --group \
  --home /opt/planet \
  --no-create-home \
  planet

sudo install -d -o planet -g planet /opt/planet/api/etc
sudo install -d -o planet -g planet /opt/planet/api/web
sudo install -d -o planet -g planet /opt/planet/admin/etc
sudo install -d -o planet -g planet /opt/planet/admin/web
sudo install -d -o planet -g planet /var/log/planet-api
sudo install -d -o planet -g planet /var/log/planet-admin

sudo install -d -o deploy -g deploy /opt/im-server
sudo install -d -o deploy -g www-data -m 755 /var/www/im-h5
sudo install -d -o deploy -g www-data -m 755 /var/www/im-admin
sudo install -d -o deploy -g www-data -m 750 /var/www/im-uploads
sudo install -d -o deploy -g www-data -m 755 /var/www/download/planet
sudo install -d -o deploy -g www-data -m 755 /var/www/download/im
```

### 7.4 stunnel 客户端

```bash
sudo install -m 600 app-stunnel.pem /etc/stunnel/app-stunnel.pem
sudo install -m 644 ca.crt /etc/stunnel/ca.crt
```

创建 `/etc/stunnel/planet-db-client.conf`：

```ini
foreground = yes
client = yes
setuid = stunnel4
setgid = stunnel4

cert = /etc/stunnel/app-stunnel.pem
CAfile = /etc/stunnel/ca.crt
verifyChain = yes
checkIP = 198.2.237.97
sslVersionMin = TLSv1.2

socket = l:TCP_NODELAY=1
socket = r:TCP_NODELAY=1

[planet-mysql-client]
accept = 127.0.0.1:3306
connect = 198.2.237.97:13306

[planet-redis-client]
accept = 127.0.0.1:6379
connect = 198.2.237.97:16379
```

创建 `/etc/systemd/system/planet-db-client-tunnel.service`：

```ini
[Unit]
Description=Planet database TLS client tunnels
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/stunnel4 /etc/stunnel/planet-db-client.conf
Restart=always
RestartSec=5
TimeoutStopSec=20
KillSignal=SIGTERM
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full

[Install]
WantedBy=multi-user.target
```

```bash
sudo chmod 600 /etc/stunnel/planet-db-client.conf
sudo systemctl disable --now stunnel4 2>/dev/null || true
sudo systemctl mask stunnel4
sudo systemctl daemon-reload
sudo systemctl enable --now planet-db-client-tunnel

sudo ss -lntp | awk '$4 ~ /:(3306|6379)$/'
```

预期仅监听 `127.0.0.1:3306` 和 `127.0.0.1:6379`。

### 7.5 应用数据库秘密

创建 `/home/deploy/app-db-secrets.env`：

```dotenv
PLANET_DB_PASSWORD=<与数据服务器一致>
IM_DB_PASSWORD=<与数据服务器一致>
PLANET_READ_PASSWORD=<与数据服务器一致>
REDIS_PASSWORD=<与数据服务器一致>
```

```bash
chmod 600 /home/deploy/app-db-secrets.env
```

---

## 8. 构建与部署 XQ API/Admin

### 8.1 安全前置条件

确认源码已经：

- 删除 API 自动创建 `13800138000` 开发用户的逻辑。
- 删除 Admin 自动创建 `admin/admin123` 的逻辑。
- 删除 `api/internal/svc/servicecontext.go` 中硬编码的 epusdt Secret。
- 不包含任何生产密码和 JWT。

`initConfigData` 修订前曾包含公开的 `epusdt_api_token`；当前基线已改为空值。每次构建前必须确认以下初始化值没有被旧分支恢复：

```go
('epusdt_pid','','epusdt 商户 PID')
('epusdt_api_token','','epusdt 签名密钥')
('epusdt_notify_url','https://uuyict.cn/v1/recharge/notify','epusdt 回调地址')
('epusdt_redirect_url','https://uuyict.cn/','epusdt 支付完成后跳转地址')
```

不得让新数据库首次启动时写入仓库中的旧 PID 或 Secret。真正的 PID/Secret 必须在 GMPay 初始化后从其 SQLite 数据库读取并同步。

### 8.2 Ubuntu 构建机编译

```bash
cd /mnt/ubuntu-share/new/planet-app-main/planet-app-main/api
go mod download
go mod verify
go test ./...
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags='-s -w' \
  -o planet-api ./api.go

cd ../admin
go mod download
go mod verify
go test ./...
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -trimpath -ldflags='-s -w' \
  -o planet-admin ./admin.go
```

记录 SHA-256：

```bash
sha256sum planet-api
sha256sum planet-admin
```

### 8.3 XQ H5 构建

```bash
cd /mnt/ubuntu-share/new/planet-app-main/planet-app-main/Planet
npm ci

EXPO_PUBLIC_API_BASE_URL=https://uuyict.cn \
  npx expo export --platform web --clear

tar -C dist -czf xq-web-dist.tar.gz .
```

产物为 `dist/`。不要从 `xq-shell` 导出业务 H5。

### 8.4 部署

将二进制、Admin `web/` 和 XQ H5 `dist/` 上传至应用服务器，再执行：

```bash
sudo install -o planet -g planet -m 755 \
  /home/deploy/planet-api.new \
  /opt/planet/api/planet-api

sudo install -o planet -g planet -m 755 \
  /home/deploy/planet-admin.new \
  /opt/planet/admin/planet-admin

sudo rsync -a --delete \
  /home/deploy/planet-admin-web/ \
  /opt/planet/admin/web/

sudo rsync -a --delete \
  /home/deploy/xq-web-dist/ \
  /opt/planet/api/web/

sudo chown -R planet:planet /opt/planet
sudo find /opt/planet/api/web /opt/planet/admin/web \
  -type d -exec chmod 755 {} \;
sudo find /opt/planet/api/web /opt/planet/admin/web \
  -type f -exec chmod 644 {} \;
```

静态文件权限错误会导致 Nginx/Go 返回 `403`，部署后必须执行权限修复。

### 8.5 API 配置

```bash
set -a
. /home/deploy/app-db-secrets.env
set +a

ACCESS_SECRET="$(openssl rand -hex 32)"
REFRESH_SECRET="$(openssl rand -hex 32)"
ADMIN_ACCESS_SECRET="$(openssl rand -hex 32)"
```

创建 `/opt/planet/api/etc/api-api-prod.yaml`：

```yaml
Name: planet-api
Host: 127.0.0.1
Port: 8888

Log:
  Mode: file
  Path: /var/log/planet-api
  Level: info
  Compress: true
  KeepDays: 14
  Stat: false

MySQL:
  Host: 127.0.0.1
  Port: 3306
  Username: planet_app
  Password: "<PLANET_DB_PASSWORD>"
  DBName: planet_app

Redis:
  Addr: 127.0.0.1:6379
  Password: "<REDIS_PASSWORD>"
  DB: 0

Auth:
  AccessSecret: "<ACCESS_SECRET>"
  AccessExpire: 86400
  RefreshSecret: "<REFRESH_SECRET>"
  RefreshExpire: 604800

WebDir: web
```

创建 `/opt/planet/admin/etc/admin-api-prod.yaml`：

```yaml
Name: planet-admin
Host: 127.0.0.1
Port: 8889

Log:
  Mode: file
  Path: /var/log/planet-admin
  Level: info
  Compress: true
  KeepDays: 14
  Stat: false

MySQL:
  Host: 127.0.0.1
  Port: 3306
  Username: planet_app
  Password: "<PLANET_DB_PASSWORD>"
  DBName: planet_app

Redis:
  Addr: 127.0.0.1:6379
  Password: "<REDIS_PASSWORD>"
  DB: 0

Auth:
  AccessSecret: "<ADMIN_ACCESS_SECRET>"
  AccessExpire: 86400

WebDir: web
```

不要把尖括号占位符原样投入生产。

```bash
sudo chown planet:planet \
  /opt/planet/api/etc/api-api-prod.yaml \
  /opt/planet/admin/etc/admin-api-prod.yaml
sudo chmod 600 \
  /opt/planet/api/etc/api-api-prod.yaml \
  /opt/planet/admin/etc/admin-api-prod.yaml
```

### 8.6 systemd

`/etc/systemd/system/planet-api.service`：

```ini
[Unit]
Description=Planet API
Requires=planet-db-client-tunnel.service
After=network-online.target planet-db-client-tunnel.service
Wants=network-online.target

[Service]
Type=simple
User=planet
Group=planet
WorkingDirectory=/opt/planet/api
ExecStart=/opt/planet/api/planet-api -f /opt/planet/api/etc/api-api-prod.yaml
Restart=always
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectHome=true
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

`/etc/systemd/system/planet-admin.service`：

```ini
[Unit]
Description=Planet Admin
Requires=planet-db-client-tunnel.service
After=network-online.target planet-db-client-tunnel.service planet-api.service
Wants=network-online.target

[Service]
Type=simple
User=planet
Group=planet
WorkingDirectory=/opt/planet/admin
ExecStart=/opt/planet/admin/planet-admin -f /opt/planet/admin/etc/admin-api-prod.yaml
Restart=always
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectHome=true
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now planet-api planet-admin

curl -fsS http://127.0.0.1:8888/v1/time
curl -fsS http://127.0.0.1:8889/v1/captcha
```

---

## 9. 构建与部署 XQIM

### 9.1 IM Server

本地打包时排除：

```text
node_modules
.env
uploads
```

服务器部署：

```bash
sudo rsync -a --delete \
  --exclude node_modules \
  --exclude .env \
  /home/deploy/im-server-release/ \
  /opt/im-server/

sudo chown -R deploy:deploy /opt/im-server
cd /opt/im-server
npm ci --omit=dev
```

确认源码已移除普通用户可访问的 CDN 管理接口。

创建 `/opt/im-server/.env`：

```dotenv
NODE_ENV=production
HOST=127.0.0.1
PORT=3002

DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=im_chat
DB_PASSWORD=<IM_DB_PASSWORD>
DB_NAME=im_chat

PLANET_DB_HOST=127.0.0.1
PLANET_DB_PORT=3306
PLANET_DB_USER=im_planet_reader
PLANET_DB_PASS=<PLANET_READ_PASSWORD>
PLANET_DB_NAME=planet_app

JWT_SECRET=<随机32字节以上>
ADMIN_JWT_SECRET=<另一个随机32字节以上>

CORS_ORIGIN=https://ndgtin.cn,https://198.200.39.151:8444
UPLOAD_DIR=/var/www/im-uploads
```

```bash
chmod 600 /opt/im-server/.env
```

创建 `/etc/systemd/system/im-server.service`：

```ini
[Unit]
Description=XQIM backend service
Requires=planet-db-client-tunnel.service
After=network-online.target planet-db-client-tunnel.service
Wants=network-online.target

[Service]
Type=simple
User=deploy
Group=deploy
WorkingDirectory=/opt/im-server
EnvironmentFile=/opt/im-server/.env
ExecStart=/usr/bin/node /opt/im-server/src/index.js
Restart=always
RestartSec=5
TimeoutStopSec=20
KillSignal=SIGTERM
LimitNOFILE=65535
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now im-server
curl -fsS http://127.0.0.1:3002/api/health
```

最终方案不使用 PM2。删除旧单元：

```bash
sudo systemctl disable --now pm2-deploy.service 2>/dev/null || true
sudo rm -f /etc/systemd/system/pm2-deploy.service
sudo systemctl daemon-reload
```

### 9.2 XQIM H5

构建机：

```bash
cd /mnt/ubuntu-share/new/planet-im-main/planet-im-main/im-h5
npm ci
npm audit --omit=dev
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

### 9.3 IM Admin

构建机：

```bash
cd /mnt/ubuntu-share/new/planet-im-main/planet-im-main/im-admin
npm ci
npm audit --omit=dev
VITE_API_BASE='' VITE_WS_BASE='' npm run build
```

部署：

```bash
sudo rsync -a --delete \
  /home/deploy/im-admin-dist/ \
  /var/www/im-admin/

sudo chown -R deploy:www-data /var/www/im-admin
sudo find /var/www/im-admin -type d -exec chmod 755 {} \;
sudo find /var/www/im-admin -type f -exec chmod 644 {} \;
```

---

## 10. 创建初始超级管理员

源码不再自动创建默认账号。生产账号使用随机密码和 bcrypt。

### 10.1 Planet Admin

```bash
command -v htpasswd >/dev/null || sudo apt install -y apache2-utils

set -a
. /home/deploy/app-db-secrets.env
set +a

PLANET_ADMIN_PASSWORD="$(openssl rand -base64 24 | tr -d '\n')"
PLANET_ADMIN_HASH="$(
  htpasswd -bnBC 12 '' "${PLANET_ADMIN_PASSWORD}" \
  | cut -d: -f2 | tr -d '\n'
)"
PLANET_ADMIN_HASH="${PLANET_ADMIN_HASH/\$2y\$/\$2a\$}"

mysql --protocol=TCP \
  -h 127.0.0.1 -P 3306 \
  -u planet_app \
  -p"${PLANET_DB_PASSWORD}" \
  -D planet_app <<SQL
INSERT INTO admin_users
  (username, password_hash, nickname, status, created_at, updated_at)
VALUES
  ('admin', '${PLANET_ADMIN_HASH}', '超级管理员', 1, NOW(3), NOW(3));
SQL
```

Planet Admin 当前没有角色字段，这个管理员即完整权限账号。
该命令仅用于空数据库初始化；如果账号已存在会失败，避免在恢复数据库后无提示重置密码。密码重置应作为单独维护操作执行。

### 10.2 IM Admin

```bash
IM_ADMIN_PASSWORD="$(openssl rand -base64 24 | tr -d '\n')"
IM_ADMIN_HASH="$(
  htpasswd -bnBC 12 '' "${IM_ADMIN_PASSWORD}" \
  | cut -d: -f2 | tr -d '\n'
)"
IM_ADMIN_HASH="${IM_ADMIN_HASH/\$2y\$/\$2a\$}"

mysql --protocol=TCP \
  -h 127.0.0.1 -P 3306 \
  -u im_chat \
  -p"${IM_DB_PASSWORD}" \
  -D im_chat <<SQL
INSERT INTO im_admins
  (username, password_hash, display_name, role, status)
VALUES
  ('admin', '${IM_ADMIN_HASH}', '超级管理员', 'super', 'active');
SQL
```

该命令同样只用于空数据库初始化；已有账号时不要重复执行。

成功写入后显示一次并立即保存到密码管理器：

```bash
printf 'Planet Admin: admin / %s\n' "${PLANET_ADMIN_PASSWORD}"
printf 'IM Admin: admin / %s\n' "${IM_ADMIN_PASSWORD}"

unset PLANET_ADMIN_PASSWORD PLANET_ADMIN_HASH
unset IM_ADMIN_PASSWORD IM_ADMIN_HASH
```

bcrypt 哈希不可反推出原密码；密码遗失只能重置。

### 10.3 创建首个 XQ 用户和邀请码

新数据库没有可用于注册的邀请码。Planet API 完成首次启动并创建 `users` 表后，在数据服务器执行一次：

```bash
cd /opt/planet-data
sudo /opt/planet-data/backup.sh

sudo apt update
sudo apt install -y python3-bcrypt

read -rp '首个用户手机号（仅数字）: ' USER_PHONE
[[ "${USER_PHONE}" =~ ^[0-9]{6,20}$ ]] || {
  echo '手机号格式错误'
  exit 1
}

read -rsp '设置登录密码（至少6位）: ' USER_PASSWORD
echo
[ "${#USER_PASSWORD}" -ge 6 ] || {
  echo '密码至少需要6位'
  unset USER_PASSWORD
  exit 1
}

PASSWORD_HASH="$(
  printf '%s' "${USER_PASSWORD}" |
  python3 -c '
import sys, bcrypt
password = sys.stdin.buffer.read()
print(bcrypt.hashpw(password, bcrypt.gensalt(rounds=12)).decode())
'
)"
unset USER_PASSWORD

INVITE_CODE="X$(openssl rand -hex 4 | cut -c1-7 | tr '[:lower:]' '[:upper:]')"
```

写入数据库：

```bash
sudo docker exec -i planet-mysql sh -c \
  'mysql -uroot --password="$(cat /run/secrets/mysql_root_password)" planet_app' <<SQL
INSERT INTO users (
  invite_code,
  phone,
  nickname,
  password_hash,
  parent_id,
  status
)
SELECT
  '${INVITE_CODE}',
  '${USER_PHONE}',
  '首位用户',
  '${PASSWORD_HASH}',
  0,
  1
WHERE NOT EXISTS (
  SELECT 1 FROM users WHERE phone = '${USER_PHONE}'
);

SELECT id, phone, nickname, invite_code, status, parent_id
FROM users
WHERE phone = '${USER_PHONE}';
SQL

sudo /opt/planet-data/backup.sh
unset PASSWORD_HASH INVITE_CODE USER_PHONE
```

查询结果中的 `invite_code` 用于后续真实用户注册。不要使用容易猜测的固定邀请码。

---

## 11. Nginx 与 HTTPS

### 11.1 WebSocket 映射

创建 `/etc/nginx/conf.d/websocket.conf`：

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}
```

### 11.2 初始 HTTP 配置

创建 `/etc/nginx/sites-available/planet-public.conf`：

```nginx
server {
    listen 80;
    server_name uuyict.cn;
    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:8888;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name ndgtin.cn;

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

server {
    listen 80;
    server_name 999901.cc;

    root /var/www/download;
    index index.html;

    location ~* \.apk$ {
        default_type application/vnd.android.package-archive;
        add_header Content-Disposition "attachment";
        add_header Cache-Control "public, max-age=3600";
        try_files $uri =404;
    }

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    server_name agbcqu.cn;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

启用：

```bash
sudo ln -sfn \
  /etc/nginx/sites-available/planet-public.conf \
  /etc/nginx/sites-enabled/planet-public.conf

sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

### 11.3 申请四张证书

DNS 生效且 TCP 80/443 已开放后：

```bash
sudo certbot --nginx --redirect -d uuyict.cn
sudo certbot --nginx --redirect -d ndgtin.cn
sudo certbot --nginx --redirect -d 999901.cc
sudo certbot --nginx --redirect -d agbcqu.cn

sudo certbot renew --dry-run
sudo systemctl enable --now certbot.timer
```

### 11.4 关键反向代理

`ndgtin.cn` 的 HTTPS server 至少包含：

```nginx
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
```

`999901.cc`：

```nginx
root /var/www/download;
index index.html;

location ~* \.apk$ {
    add_header Content-Disposition 'attachment';
    add_header Cache-Control 'public, max-age=3600';
    try_files $uri =404;
}

location / {
    try_files $uri $uri/ =404;
}
```

### 11.5 mobileconfig MIME

`/etc/nginx/mime.types` 的 `types` 块内加入：

```nginx
application/x-apple-aspen-config mobileconfig;
```

然后：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

验证：

```bash
curl -I https://999901.cc/planet/xq-v3.mobileconfig
```

必须返回：

```text
Content-Type: application/x-apple-aspen-config
```

`application/octet-stream` 会让 iPhone 只下载普通文件，不能正确识别描述文件。

### 11.6 临时 IP 管理后台

生成 IP SAN 自签名证书：

```bash
sudo install -d -m 700 /etc/nginx/ssl

sudo openssl req \
  -x509 -nodes -newkey rsa:3072 -days 365 \
  -keyout /etc/nginx/ssl/admin-ip.key \
  -out /etc/nginx/ssl/admin-ip.crt \
  -subj '/CN=198.200.39.151' \
  -addext 'subjectAltName=IP:198.200.39.151'

sudo chmod 600 /etc/nginx/ssl/admin-ip.key
```

创建 `/etc/nginx/conf.d/admin-rate-limit.conf`：

```nginx
limit_req_zone $binary_remote_addr zone=admin_login:10m rate=5r/m;
```

`/etc/nginx/sites-available/admin-ip.conf` 需要：

- `8443 ssl` → `127.0.0.1:8889`
- `8444 ssl` → `/var/www/im-admin`
- `8444` 的 `/api/`、`/ws/` → `127.0.0.1:3002`
- 登录接口使用 `limit_req zone=admin_login burst=5 nodelay`

完整参考配置：

```nginx
server {
    listen 8443 ssl;
    server_name 198.200.39.151;

    ssl_certificate /etc/nginx/ssl/admin-ip.crt;
    ssl_certificate_key /etc/nginx/ssl/admin-ip.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy no-referrer always;

    location = /v1/auth/login {
        limit_req zone=admin_login burst=5 nodelay;
        proxy_pass http://127.0.0.1:8889;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:8889;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 8444 ssl;
    server_name 198.200.39.151;

    ssl_certificate /etc/nginx/ssl/admin-ip.crt;
    ssl_certificate_key /etc/nginx/ssl/admin-ip.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/im-admin;
    index index.html;
    client_max_body_size 20m;

    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy no-referrer always;

    location = /api/admin-auth/login {
        limit_req zone=admin_login burst=5 nodelay;
        proxy_pass http://127.0.0.1:3002;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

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
    }

    location /uploads/im/ {
        alias /var/www/im-uploads/;
        expires 30d;
    }

    location /assets/ {
        try_files $uri =404;
        expires 1y;
    }

    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control no-cache;
    }
}
```

```bash
sudo ln -sfn \
  /etc/nginx/sites-available/admin-ip.conf \
  /etc/nginx/sites-enabled/admin-ip.conf
sudo nginx -t
sudo systemctl reload nginx
```

当前两个端口暂时对所有公网 IP 开放。后续必须改为固定 IP 或 WireGuard。

---

## 12. GMPay / epusdt

### 12.1 Docker 部署

```bash
sudo install -d -o deploy -g deploy -m 700 /opt/epusdt/data
cd /opt/epusdt
```

启动容器前必须先保护公网安装入口：

```bash
sudo htpasswd -cB /etc/nginx/.epusdt-install-users installer

sudo sed -i \
  '/server_name agbcqu\.cn;/a\
    auth_basic "Epusdt installation";\
    auth_basic_user_file /etc/nginx/.epusdt-install-users;' \
  /etc/nginx/sites-available/planet-public.conf

sudo nginx -t
sudo systemctl reload nginx
curl -I https://agbcqu.cn/
```

预期为 `401 Unauthorized`，确认后才能启动 epusdt。

创建 `compose.yaml`：

```yaml
services:
  epusdt:
    image: gmwallet/epusdt@sha256:9d2fef82fb875e83f968870bee010ce593ef7bcb5362d09ef1c7f871fa27c55e
    container_name: planet-epusdt
    restart: unless-stopped
    environment:
      EPUSDT_CONFIG: /data/.env
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - ./data:/data
```

该摘要是本次生产部署已验收的镜像。升级前在预生产环境重新验收，并用下面的命令记录新 RepoDigest：

```bash
sudo docker image inspect gmwallet/epusdt:latest \
  --format '{{index .RepoDigests 0}}'
```

从零重建应使用已经验收过的 tag 或 digest，不要直接依赖会变化的 `latest`。

```bash
sudo docker compose up -d
sudo docker compose ps
```

安装配置：

```text
应用地址：https://agbcqu.cn
SQLite：/data/epusdt.db
订单有效期：30 分钟
回调重试：3 次
```

安装完成、管理员密码修改并确认 `/sign-in` 可用后，删除临时 Basic Auth：

```bash
sudo sed -i \
  '/auth_basic "Epusdt installation";/d;
   /auth_basic_user_file \/etc\/nginx\/.epusdt-install-users;/d' \
  /etc/nginx/sites-available/planet-public.conf

sudo nginx -t
sudo systemctl reload nginx
sudo rm -f /etc/nginx/.epusdt-install-users
```

### 12.2 Planet 配置

把 GMPay 后台创建的 PID 和 Secret 写入 `planet_app.configs`：

```text
epusdt_endpoint     http://127.0.0.1:8000
epusdt_pid          <实际 PID>
epusdt_api_token    <实际 Secret Key>
epusdt_notify_url   https://uuyict.cn/v1/recharge/notify
epusdt_redirect_url https://uuyict.cn/
```

在应用服务器直接从 GMPay SQLite 读取，避免把 Secret 输出到终端：

```bash
EPUSDT_PID="$(
  sudo sqlite3 /opt/epusdt/data/epusdt.db \
  "SELECT pid FROM api_keys
   WHERE status=1 AND deleted_at IS NULL LIMIT 1;"
)"

EPUSDT_SECRET="$(
  sudo sqlite3 /opt/epusdt/data/epusdt.db \
  "SELECT secret_key FROM api_keys
   WHERE status=1 AND deleted_at IS NULL LIMIT 1;"
)"

test -n "${EPUSDT_PID}"
test -n "${EPUSDT_SECRET}"

set -a
. /home/deploy/app-db-secrets.env
set +a

mysql --protocol=TCP \
  -h 127.0.0.1 -P 3306 \
  -u planet_app \
  -p"${PLANET_DB_PASSWORD}" \
  -D planet_app <<SQL
UPDATE configs
SET value='http://127.0.0.1:8000'
WHERE \`key\`='epusdt_endpoint';

UPDATE configs
SET value='${EPUSDT_PID}'
WHERE \`key\`='epusdt_pid';

UPDATE configs
SET value='${EPUSDT_SECRET}'
WHERE \`key\`='epusdt_api_token';

UPDATE configs
SET value='https://uuyict.cn/v1/recharge/notify'
WHERE \`key\`='epusdt_notify_url';

UPDATE configs
SET value='https://uuyict.cn/'
WHERE \`key\`='epusdt_redirect_url';
SQL

unset EPUSDT_PID EPUSDT_SECRET
```

必须验证：

- 创建订单返回 `trade_id`、收款地址和支付 URL。
- 实际小额付款后回调签名正确。
- 重复回调不会重复入账。
- 金额和订单状态严格校验。

当前已经验证订单创建；真实付款与完整回调应在每次重建后重新测试。

### 12.3 收款地址轮换

地址约每三天变更时，只需在 GMPay 后台操作：

1. 新增并启用新 TRC20 地址。
2. 禁用旧地址，不要立即删除。
3. 等旧地址相关订单全部过期或到账后再删除。
4. 始终保留至少一个启用地址。

无需重启 Docker、Nginx 或 Planet API。

### 12.4 epusdt 备份

备份内容至少包含 `/opt/epusdt/data/`。

创建 `/usr/local/sbin/backup-epusdt`：

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SOURCE=/opt/epusdt/data
BACKUP=/var/backups/epusdt
STAMP="$(date +%Y%m%d_%H%M%S)"
WORK="$(mktemp -d)"
FINAL="${BACKUP}/epusdt_${STAMP}.tar.gz"

trap 'rm -rf "${WORK}"' EXIT

mkdir -p "${BACKUP}"

sqlite3 "${SOURCE}/epusdt.db" \
  ".backup '${WORK}/epusdt.db'"

if [ -f "${SOURCE}/runtime/epusdt-runtime.db" ]; then
  sqlite3 "${SOURCE}/runtime/epusdt-runtime.db" \
    ".backup '${WORK}/epusdt-runtime.db'"
fi

install -m 600 "${SOURCE}/.env" "${WORK}/config.env"

tar -C "${WORK}" -czf "${FINAL}.tmp" .
gzip -t "${FINAL}.tmp"
mv "${FINAL}.tmp" "${FINAL}"
chmod 600 "${FINAL}"

find "${BACKUP}" \
  -type f -name 'epusdt_*.tar.gz' -mtime +14 -delete

echo "Backup completed: ${FINAL}"
```

```bash
sudo install -d -m 700 /var/backups/epusdt
sudo chmod 700 /usr/local/sbin/backup-epusdt
```

创建 `/etc/systemd/system/epusdt-backup.service`：

```ini
[Unit]
Description=Backup GMPay SQLite databases
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
User=root
ExecStart=/usr/local/sbin/backup-epusdt
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
NoNewPrivileges=true
```

创建 `/etc/systemd/system/epusdt-backup.timer`：

```ini
[Unit]
Description=Run GMPay backup every day

[Timer]
OnCalendar=*-*-* 03:30:00
Persistent=true
RandomizedDelaySec=300
Unit=epusdt-backup.service

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now epusdt-backup.timer
sudo systemctl start epusdt-backup.service
sudo systemctl list-timers epusdt-backup.timer --no-pager
sudo sh -c 'gzip -t /var/backups/epusdt/epusdt_*.tar.gz'
```

---

## 13. Android WebView 壳

### 13.1 架构

```text
XQ APK → Expo/React Native WebView → https://uuyict.cn
XQIM APK → Expo/React Native WebView → https://ndgtin.cn
```

APK 内不包含业务 H5 `dist`。只更新 H5 时无需重新发布 APK。

### 13.2 壳配置

XQ：

```text
planet-app-main/planet-app-main/xq-shell/src/app/index.tsx
const APP_URL = 'https://uuyict.cn';
```

XQIM：

```text
planet-im-main/planet-im-main/xqim-shell/src/app/index.tsx
const APP_URL = 'https://ndgtin.cn';
```

### 13.3 EAS 构建

每个项目的 `eas.json`：

```json
{
  "build": {
    "preview": {
      "distribution": "internal",
      "autoIncrement": true,
      "android": {
        "buildType": "apk"
      }
    }
  }
}
```

```bash
cd <xq-shell 或 xqim-shell>
npm ci
npx expo install --check
npx tsc --noEmit
npx expo-doctor

EAS_NO_VCS=1 npx eas-cli@latest build \
  --platform android \
  --profile preview
```

升级要求：

- 必须使用原 EAS 项目和同一个 Android Keystore。
- `versionCode` 必须递增。
- XQ 与 XQIM 各自独立签名。
- Keystore 丢失后无法覆盖升级旧 APK。

凭据必须离线加密备份：

```bash
EAS_NO_VCS=1 npx eas-cli@latest credentials -p android
```

### 13.4 APK 发布

```bash
sudo install -o deploy -g www-data -m 644 \
  /home/deploy/XQ-new.apk \
  /var/www/download/planet/app.apk.new
sudo mv \
  /var/www/download/planet/app.apk.new \
  /var/www/download/planet/app.apk

sudo install -o deploy -g www-data -m 644 \
  /home/deploy/XQIM-new.apk \
  /var/www/download/im/app.apk.new
sudo mv \
  /var/www/download/im/app.apk.new \
  /var/www/download/im/app.apk
```

验证：

```bash
curl -I https://999901.cc/planet/app.apk
curl -I https://999901.cc/im/app.apk
sha256sum \
  /var/www/download/planet/app.apk \
  /var/www/download/im/app.apk
```

必须在真机执行一次旧版覆盖升级测试。

---

## 14. iOS WebClip

### 14.1 最终方案

```text
下载页 → .mobileconfig → 设置中安装描述文件
→ 桌面 WebClip 图标 → 打开远程 H5
```

这不是 IPA，也不是企业 App：

- 不登记 UDID。
- 不需要 App Store。
- 所有人都能安装。
- 原生推送、后台运行和系统接口能力有限。

`app.ipa`、`im.ipa` 是 Ad Hoc 包，仅适用于描述文件中登记的设备，不用于公开下载。

### 14.2 一门 APP 生成

分别创建：

```text
XQ
显示名称：XQ
URL：https://uuyict.cn

XQIM
显示名称：XQIM
URL：https://ndgtin.cn
```

注意：

- “免签版基本信息”图标和“网站应用 WebClips”桌面图标都要上传。
- 图标必须为无透明白边的方形 PNG。
- 修改图标后必须重新生成描述文件。

当前文件：

```text
/var/www/download/planet/xq-v3.mobileconfig
/var/www/download/im/xqim-v3.mobileconfig
```

### 14.3 下载页

用户入口保持：

```text
https://999901.cc/planet/
https://999901.cc/im/
```

仓库中的下载页模板历史上曾包含 `itms-services` 代码；当前基线已切换 WebClip。重新部署前必须检查旧分支没有把它恢复：

```bash
rg -n 'itms-services|manifestUrl' \
  app-install/install/index.html \
  im-install/install/index.html
```

正常情况下应无结果。如果有结果，停止发布并替换为下面的 WebClip 链接，同时把 iOS 提示改为“下载描述文件 → 设置 → 通用 → VPN与设备管理 → 安装”。

HTML 内部按钮：

```javascript
// Planet index.html
document.getElementById('iosBtn').href = 'xq-v3.mobileconfig';

// IM index.html
document.getElementById('iosBtn').href = 'xqim-v3.mobileconfig';
```

准备发布文件：

```text
app-install/install/index.html
app-install/install/icon.png
xq-v3.mobileconfig

im-install/install/index.html
im-install/install/icon.png
xqim-v3.mobileconfig
```

`.mobileconfig` 由一门 APP 生成，不存在于源码仓库时，必须从发布备份恢复。Windows 上传示例：

```powershell
scp `
  -i "$env:USERPROFILE\.ssh\planet_app_server" `
  -P 22714 `
  "E:\release\xq-v3.mobileconfig" `
  "E:\release\xqim-v3.mobileconfig" `
  "E:\release\planet-download-index.html" `
  "E:\release\im-download-index.html" `
  deploy@198.200.39.151:/home/deploy/

scp `
  -i "$env:USERPROFILE\.ssh\planet_app_server" `
  -P 22714 `
  "E:\ubuntu-share\new\app-install\install\icon.png" `
  deploy@198.200.39.151:/home/deploy/xq-download-icon.png

scp `
  -i "$env:USERPROFILE\.ssh\planet_app_server" `
  -P 22714 `
  "E:\ubuntu-share\new\im-install\install\icon.png" `
  deploy@198.200.39.151:/home/deploy/xqim-download-icon.png
```

服务器安装：

```bash
sudo install -o deploy -g www-data -m 644 \
  /home/deploy/xq-v3.mobileconfig \
  /var/www/download/planet/xq-v3.mobileconfig

sudo install -o deploy -g www-data -m 644 \
  /home/deploy/xqim-v3.mobileconfig \
  /var/www/download/im/xqim-v3.mobileconfig

sudo install -o deploy -g www-data -m 644 \
  /home/deploy/planet-download-index.html \
  /var/www/download/planet/index.html

sudo install -o deploy -g www-data -m 644 \
  /home/deploy/im-download-index.html \
  /var/www/download/im/index.html

sudo install -o deploy -g www-data -m 644 \
  /home/deploy/xq-download-icon.png \
  /var/www/download/planet/icon.png

sudo install -o deploy -g www-data -m 644 \
  /home/deploy/xqim-download-icon.png \
  /var/www/download/im/icon.png
```

发布后再次确认生产 HTML 不含旧流程：

```bash
curl -fsS https://999901.cc/planet/ \
  | awk '/xq-v3\.mobileconfig/'
curl -fsS https://999901.cc/im/ \
  | awk '/xqim-v3\.mobileconfig/'
```

不要在 Bash 中直接执行 JavaScript。必须写入 `index.html`。

旧的以下流程已废弃：

```text
itms-services → manifest.plist → app.ipa
```

### 14.4 更新 WebClip

1. 在一门 APP 修改并保存 WebClips 配置。
2. 重新点击“生成”。
3. 下载新文件，例如 `xq-v4.mobileconfig`。
4. 上传并修改下载页内部链接。
5. 用户删除旧描述文件和旧桌面图标。
6. 用户继续从原地址 `/planet/` 或 `/im/` 重新安装。

用户访问地址无需添加 `?v=4`。

---

## 15. 上线验收

### 15.1 数据服务器

```bash
cd /opt/planet-data
sudo docker compose ps

sudo systemctl is-active \
  docker \
  planet-db-tunnel \
  planet-db-backup.timer \
  fail2ban

sudo ss -lntp \
  | awk '$4 ~ /:(3306|6379|13306|16379|40661)$/'
```

预期：

- MySQL、Redis healthy。
- 原始 `3306/6379` 只监听 `127.0.0.1`。
- TLS `13306/16379` 只允许应用服务器访问。

### 15.2 应用服务器

```bash
for unit in \
  planet-db-client-tunnel \
  planet-api \
  planet-admin \
  im-server \
  nginx \
  docker \
  epusdt-backup.timer \
  certbot.timer \
  fail2ban
do
  printf '%-30s ' "${unit}"
  systemctl is-active "${unit}"
done

sudo systemctl --failed --no-pager
```

```bash
curl -fsS http://127.0.0.1:8888/v1/time
curl -fsS http://127.0.0.1:8889/v1/captcha
curl -fsS http://127.0.0.1:3002/api/health

curl -fsSI https://uuyict.cn/
curl -fsS https://ndgtin.cn/api/health
curl -fsSI https://999901.cc/planet/app.apk
curl -fsSI https://999901.cc/im/app.apk
curl -fsSI https://999901.cc/planet/xq-v3.mobileconfig
curl -fsSI https://agbcqu.cn/sign-in
curl -kI https://198.200.39.151:8443/
curl -kI https://198.200.39.151:8444/
```

### 15.3 业务验收

- XQ 注册、登录、验证码、Token 刷新。
- XQ 首个用户和邀请码创建。
- XQ 充值订单创建、真实小额支付、回调、重复回调幂等。
- 提现申请和管理审核。
- XQIM 注册、登录、Planet 账号绑定审核。
- 群聊、私聊、图片上传、消息撤回。
- WebSocket 长连接。
- Planet Admin 与 IM Admin 超级账号登录。
- Android APK 全新安装与覆盖升级。
- iOS WebClip 下载、设置安装、图标和 H5 打开。
- 双机重启后全部服务自动恢复。

---

## 16. 发布与回滚

### 16.1 发布前

1. 执行数据库和 epusdt 备份。
2. 记录当前二进制、H5、APK 的 SHA-256。
3. 保留上一版本。
4. 在构建机完成测试和依赖审计。
5. 先后端、再 H5、最后 APK。

### 16.2 Go 服务原子替换

```bash
STAMP="$(date +%Y%m%d_%H%M%S)"

sudo cp -a /opt/planet/api/planet-api \
  "/opt/planet/api/planet-api.backup-${STAMP}"

sudo install -o planet -g planet -m 755 \
  /home/deploy/planet-api.new \
  /opt/planet/api/planet-api

sudo systemctl restart planet-api
```

失败时恢复备份并重启。

Planet Admin 同样发布：

```bash
STAMP="$(date +%Y%m%d_%H%M%S)"
sudo cp -a /opt/planet/admin/planet-admin \
  "/opt/planet/admin/planet-admin.backup-${STAMP}"

sudo install -o planet -g planet -m 755 \
  /home/deploy/planet-admin.new \
  /opt/planet/admin/planet-admin

sudo systemctl restart planet-admin
curl -fsS http://127.0.0.1:8889/v1/captcha
```

### 16.3 IM Server

```bash
STAMP="$(date +%Y%m%d_%H%M%S)"
sudo cp -a /opt/im-server "/opt/im-server.backup-${STAMP}"

sudo rsync -a --delete \
  --exclude .env \
  /home/deploy/im-server-release/ \
  /opt/im-server/

cd /opt/im-server
npm ci --omit=dev
sudo systemctl restart im-server
```

### 16.4 H5

XQ H5：

```bash
rm -rf /tmp/xq-web-next
mkdir -p /tmp/xq-web-next
tar -xzf /home/deploy/xq-web-dist.tar.gz \
  -C /tmp/xq-web-next

sudo chown -R planet:planet /tmp/xq-web-next
sudo find /tmp/xq-web-next -type d -exec chmod 755 {} \;
sudo find /tmp/xq-web-next -type f -exec chmod 644 {} \;

STAMP="$(date +%Y%m%d_%H%M%S)"
sudo mv /opt/planet/api/web \
  "/opt/planet/api/web.backup-${STAMP}"
sudo mv /tmp/xq-web-next /opt/planet/api/web
sudo chown -R planet:planet /opt/planet/api/web

curl -fsSI https://uuyict.cn/
```

XQIM H5 与 IM Admin 使用准备目录后再切换：

```bash
STAMP="$(date +%Y%m%d_%H%M%S)"

rm -rf /tmp/im-h5-next /tmp/im-admin-next
mkdir -p /tmp/im-h5-next /tmp/im-admin-next
rsync -a /home/deploy/im-h5-dist/ /tmp/im-h5-next/
rsync -a /home/deploy/im-admin-dist/ /tmp/im-admin-next/

sudo chown -R deploy:www-data \
  /tmp/im-h5-next /tmp/im-admin-next
sudo find /tmp/im-h5-next /tmp/im-admin-next \
  -type d -exec chmod 755 {} \;
sudo find /tmp/im-h5-next /tmp/im-admin-next \
  -type f -exec chmod 644 {} \;

sudo mv /var/www/im-h5 \
  "/var/www/im-h5.backup-${STAMP}"
sudo mv /tmp/im-h5-next /var/www/im-h5

sudo mv /var/www/im-admin \
  "/var/www/im-admin.backup-${STAMP}"
sudo mv /tmp/im-admin-next /var/www/im-admin

curl -fsS https://ndgtin.cn/api/health
curl -kI https://198.200.39.151:8444/
```

失败时用对应 `.backup-时间戳` 目录恢复。不要在正在服务的目录中执行不完整覆盖。

### 16.5 下载页、APK 与 WebClip 回滚

每次替换前备份：

```bash
STAMP="$(date +%Y%m%d_%H%M%S)"
sudo cp -a /var/www/download \
  "/var/www/download.backup-${STAMP}"
```

APK 使用 `.new` 后缀安装完成再 `mv`；WebClip 使用新版本文件名并最后修改 `index.html`。回滚时恢复上一版 `index.html` 和 APK 即可，旧 `.mobileconfig` 文件暂时保留，确认无用户依赖后再清理。

数据库 schema 由应用自动迁移；回滚旧二进制前必须确认它兼容新表结构。

---

## 17. 日常运维

### 17.1 每日

- 确认首页和健康接口可访问。
- 确认数据库与 epusdt 备份有新文件。
- 检查磁盘使用率。
- 检查 systemd failed unit。

```bash
df -hT
systemctl --failed --no-pager
```

### 17.2 每周

- 查看 Nginx、API、IM 错误日志。
- 检查证书剩余时间。
- 检查异常登录和 fail2ban。
- 检查收款地址和待处理订单。

```bash
sudo journalctl -u planet-api --since '7 days ago' --no-pager
sudo journalctl -u planet-admin --since '7 days ago' --no-pager
sudo journalctl -u im-server --since '7 days ago' --no-pager
sudo fail2ban-client status
sudo certbot certificates
```

### 17.3 每月/每季度

- 更新 Ubuntu 安全补丁。
- 测试数据库恢复。
- 验证 Android 覆盖升级。
- 检查 stunnel 和 JWT 密钥轮换计划。
- 下载并验证异地备份。

---

## 18. 已知风险与后续建议

### 高优先级

1. `8443/8444` 当前对全网开放。应迁移到 WireGuard 或固定管理 IP 白名单。
2. 数据服务器仍使用 root/密码 SSH 时，应建立普通 sudo 用户、密钥登录并关闭 root 密码。
3. GMPay 初始管理员密码曾可能出现在截图中，应立即轮换。
4. 当前备份主要在本机，应同步到对象存储或异地服务器。
5. 必须完成一次真实小额充值及回调幂等测试。

### 中优先级

1. 为首页、API、WebSocket、证书和备份配置自动监控告警。
2. 把 epusdt 镜像从 `latest` 固定到经过验证的版本或 digest。
3. 给日志设置容量与保留策略。
4. 使用 CDN/对象存储承载 APK 和上传文件，避免占满应用服务器带宽。
5. 把每版 `.mobileconfig` 与下载页作为发布归档保存，避免服务器文件成为唯一副本。

### 扩容建议

出现以下情况时升级为高可用：

- CPU 长期超过 60%。
- WebSocket 并发明显增加。
- APK/图片流量占满带宽。
- 业务要求维护时不停机。

扩容顺序：

1. APK 和上传文件迁移对象存储/CDN。
2. 增加第二台应用服务器和负载均衡。
3. Socket.io 使用 Redis Adapter。
4. MySQL 增加主从与自动故障切换。
5. Redis 使用 Sentinel/集群或云托管。

---

## 19. 明确废弃的旧方案

以后不得继续照抄：

- PM2 管理 `im-server`。
- SysV `stunnel4.service`。
- `app-admin.*`、`im-admin.*` 等六域名模板。
- 数据库明文公网连接。
- Capacitor/Gradle 构建 XQIM 生产 APK。
- `itms-services + manifest.plist + app.ipa` 面向全部 iPhone。
- 默认账号 `admin/admin123`。
- 自动创建手机号 `13800138000`。
- 仓库旧 Keystore 和公开口令。

---

## 20. 重建完成签字清单

```text
[ ] 两台 Ubuntu 24.04、安全更新、时区、swap
[ ] SSH 密钥、UFW、云安全组、fail2ban
[ ] MySQL/Redis healthy 且仅本机监听
[ ] stunnel 双向验证和 systemd 自启
[ ] 数据库与最小权限账号
[ ] 数据库备份、epusdt 备份、恢复演练
[ ] Planet API/Admin systemd
[ ] IM Server systemd（无 PM2）
[ ] XQ/XQIM H5 和两个 Admin
[ ] 四域名 HTTPS 与 Certbot 自动续期
[ ] 8443/8444 管理入口及限速
[ ] GMPay PID/Secret/回调/真实付款
[ ] 两个超级管理员
[ ] 两个 Android APK 与覆盖升级
[ ] 两个 WebClip 与正确 mobileconfig MIME
[ ] 双机重启验收
[ ] 密钥和 Keystore 离线备份
[ ] 异地备份与监控告警
```

