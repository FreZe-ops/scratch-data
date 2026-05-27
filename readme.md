# scratch-data

Baccarat scratch API + Playwright sessions.

## Mongo local trên VPS (giảm lag, thay Mongo xa)

VPS freze (Ubuntu 22.04, CPU không AVX) **không chạy Mongo 5+**. Cài native **4.4** qua script:

```bash
cd /var/www/api-bcr/api-bcr
git pull

sudo MONGO_ADMIN_PASS='mat_khau_admin' MONGO_APP_PASS='mat_khau_app' \
  bash scripts/vps-install-mongo44.sh
```

Sau đó `.env`:

```env
URL_CONNECT_MONGODB="mongodb://bcr_app:mat_khau_app@127.0.0.1:27017/db_bacarat"
```

Migrate từ Mongo cũ rồi tune:

```bash
mongodump --uri="mongodb://USER:PASS@HOST:27017/db_bacarat?authSource=admin" --out=/tmp/mongo-migrate
mongorestore --uri="mongodb://127.0.0.1:27017" --db=db_bacarat /tmp/mongo-migrate/db_bacarat
pm2 stop all && bash scripts/vps-tune-production.sh
```

Log cài đặt: `/var/log/mongo44-install.log`

## Ổn định lâu dài (disk / Mongo / log PM2)

**Chạy 1 lần** sau cài Mongo hoặc khi từng bị full disk:

```bash
cd /var/www/api-bcr/api-bcr
git pull
sudo bash scripts/vps-setup-stability.sh
```

Script tự làm:

- Tắt Mongo FTDC (nguyên nhân crash khi disk đầy)
- Giới hạn `mongod.log`, journald, PM2 log (50MB × 7)
- Cron **6 giờ/lần** dọn log + start lại `mongod` nếu chết
- Giới hạn `totalRound` tối đa **400/bàn** (`.env`: `MAX_TOTAL_ROUNDS_PER_TABLE`)

Log bảo trì: `/var/log/bcr-maintenance.log`

`vps-tune-production.sh` cũng gọi bước stability ở cuối.

## VPS — chạy 1 lần sau deploy / khi chậm / 502

```bash
cd /var/www/api-bcr/api-bcr   # hoặc path clone GitHub
cp .env.example .env          # lần đầu
nano .env                     # Mongo, JWT, accounts

# Mongo VPS nhanh (khuyên dùng nếu whitelist IP freze):
# FAST_MONGO_URL='mongodb://USER:PASS@103.90.226.14:27017/db_bacarat' bash scripts/vps-tune-production.sh

bash scripts/vps-tune-production.sh
```

## .env production quan trọng

```env
SERVER_VERBOSE_LOG=false
POLL_INTERVAL_MS=2000
MAX_TOTAL_ROUNDS_PER_TABLE=400
URL_CONNECT_MONGODB=...
JWT_SECRET=...   # cùng secret FE login
```

## PM2 hàng ngày

```bash
pm2 list
pm2 logs server_sexy --lines 30
pm2 monit
# Cập nhật code:
pm2 stop server_sexy && git pull && npm install && pm2 restart server_sexy
```

**Không** dùng `pm2 restart all`.

## FE lobby

Build FE mới (dedupe request + pool 6 concurrent). `REACT_APP_URL_API_CASINO=https://api.hacksexy.online`
