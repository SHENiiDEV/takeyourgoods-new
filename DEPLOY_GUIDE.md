# 🚀 Полное руководство по деплою TakeYourGoods AI

## 📌 Параметры окружения и сервера
* **Домен:** `takeyourgoods.co.uk` (и `www.takeyourgoods.co.uk`)
* **Путь к проекту:** `/var/www/forex/takeyourgoods.co.uk`
* **PHP-FPM:** `php8.4-fpm` (сокет `/run/php/php8.4-fpm.sock`)
* **Веб-сервер:** `nginx`
* **Пользователь / группа:** `www-data:www-data`
* **База данных:** SQLite (`database/database.sqlite`) или MySQL / PostgreSQL

---

## 🔐 1. Полный `.env` файл для Production

Создайте или отредактируйте файл `/var/www/forex/takeyourgoods.co.uk/.env`:

```dotenv
APP_NAME="TakeYourGoods AI"
APP_ENV=production
APP_KEY=base64:CKM/oHu7h2TojnUP5p4mx/GW/V1uhIzFxQ8BWZ1Cimc=
APP_DEBUG=false
APP_URL=https://takeyourgoods.co.uk

APP_LOCALE=en
APP_FALLBACK_LOCALE=en
APP_FAKER_LOCALE=en_US

APP_MAINTENANCE_DRIVER=file
BCRYPT_ROUNDS=12

LOG_CHANNEL=stack
LOG_STACK=single
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=error

# База данных (по умолчанию SQLite)
DB_CONNECTION=sqlite
# При использовании MySQL раскомментируйте:
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=takeyourgoods
# DB_USERNAME=takeyourgoods_user
# DB_PASSWORD=your_secure_password

SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_ENCRYPT=false
SESSION_PATH=/
SESSION_DOMAIN=.takeyourgoods.co.uk

BROADCAST_CONNECTION=log
FILESYSTEM_DISK=local
QUEUE_CONNECTION=sync
CACHE_STORE=database

# Hostinger SMTP Mail Configuration
MAIL_MAILER=smtp
MAIL_SCHEME=smtps
MAIL_HOST=smtp.hostinger.com
MAIL_PORT=465
MAIL_USERNAME="info@takeyourgoods.co.uk"
MAIL_PASSWORD="Y6782UT!jsa"
MAIL_ENCRYPTION=ssl
MAIL_FROM_ADDRESS="info@takeyourgoods.co.uk"
MAIL_FROM_NAME="TakeYourGoods AI"

# UK Merchant of Record Requisites (COLCHESTER LTD)
COMPANY_NAME="COLCHESTER LTD"
COMPANY_NUMBER="16113808"
COMPANY_ADDRESS="Dept 6898 126 East Ferry Road, Canary Wharf, London, England, E14 9FP"
COMPANY_EMAIL="info@takeyourgoods.co.uk"

# AI Sourcing Engine (DeepSeek)
DEEPSEEK_API_KEY=
DEEPSEEK_MODEL="deepseek-chat"
DEEPSEEK_BASE_URL="https://api.deepseek.com/v1"

VITE_APP_NAME="${APP_NAME}"
```

> ⚠️ *Если ключ `APP_KEY` генерируется заново на сервере, выполните `php8.4 artisan key:generate`.*

---

## 🌐 2. Конфигурация Nginx

Создайте файл `/etc/nginx/sites-available/takeyourgoods.co.uk.conf`:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name takeyourgoods.co.uk www.takeyourgoods.co.uk;

    # Авторедирект с HTTP на HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name takeyourgoods.co.uk www.takeyourgoods.co.uk;

    root /var/www/forex/takeyourgoods.co.uk/public;
    index index.php index.html;

    # SSL сертификаты (Let's Encrypt Certbot)
    ssl_certificate /etc/letsencrypt/live/takeyourgoods.co.uk/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/takeyourgoods.co.uk/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    charset utf-8;
    client_max_body_size 64M;

    # Gzip компрессия для быстродействия
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml application/json application/javascript application/rss+xml application/atom+xml image/svg+xml;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { 
        access_log off; 
        log_not_found off; 
    }
    
    location = /robots.txt  { 
        access_log off; 
        log_not_found off; 
    }

    # Кэширование статических ассетов (Vite сборка, изображения, шрифты, PDF)
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff|woff2|ttf|svg|webp|pdf)$ {
        expires 30d;
        access_log off;
        add_header Cache-Control "public, no-transform";
        try_files $uri /index.php?$query_string;
    }

    # Обработка PHP через PHP-FPM 8.4
    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_index index.php;
        fastcgi_hide_header X-Powered-By;
        fastcgi_buffer_size 128k;
        fastcgi_buffers 4 256k;
        fastcgi_busy_buffers_size 256k;
        fastcgi_read_timeout 300;
    }

    # Защита скрытых файлов и служебных каталогов
    location ~ /\.(?!well-known).* {
        deny all;
    }

    location ~ ^/(storage|bootstrap/cache)/.*\.php$ {
        deny all;
    }

    error_log /var/log/nginx/takeyourgoods.co.uk.error.log error;
    access_log /var/log/nginx/takeyourgoods.co.uk.access.log combined;
}
```

Активация сайта в Nginx:
```bash
sudo ln -sf /etc/nginx/sites-available/takeyourgoods.co.uk.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## ⚙️ 3. Настройка PHP-FPM 8.4 Pool

Проверьте или настройте пул `/etc/php/8.4/fpm/pool.d/www.conf` (или создайте отдельный пул `/etc/php/8.4/fpm/pool.d/takeyourgoods.conf`):

```ini
[takeyourgoods]
user = www-data
group = www-data

listen = /run/php/php8.4-fpm.sock
listen.owner = www-data
listen.group = www-data
listen.mode = 0660

pm = dynamic
pm.max_children = 20
pm.start_servers = 4
pm.min_spare_servers = 2
pm.max_spare_servers = 6
pm.max_requests = 500

; Рекомендуемые директивы PHP
php_admin_value[memory_limit] = 256M
php_admin_value[max_execution_time] = 120
php_admin_value[upload_max_filesize] = 32M
php_admin_value[post_max_size] = 32M
php_admin_value[expose_php] = Off
```

Перезапуск PHP-FPM:
```bash
sudo systemctl restart php8.4-fpm
```

---

## 📦 4. Пошаговые команды для деплоя на сервере

### Шаг 1: Клонирование / обновление репозитория
```bash
sudo mkdir -p /var/www/forex
cd /var/www/forex

# Если первый раз:
sudo git clone https://github.com/SHENiiDEV/takeyourgoods-new.git takeyourgoods.co.uk
cd /var/www/forex/takeyourgoods.co.uk

# Если обновление существующего:
cd /var/www/forex/takeyourgoods.co.uk
sudo git fetch origin
sudo git reset --hard origin/main
```

### Шаг 2: Установка зависимостей Backend & Frontend
```bash
# Установка Composer зависимостей (без dev-пакетов, с автозагрузкой)
composer install --no-dev --optimize-autoloader

# Установка NPM зависимостей и сборка Vite ассетов
npm ci
npm run build
```

### Шаг 3: Настройка базы данных и хранилища
```bash
# Создание SQLite файла (если используется SQLite)
mkdir -p database
touch database/database.sqlite

# Симлинк для публичных файлов
php8.4 artisan storage:link

# Миграции
php8.4 artisan migrate --force

# Очистка и кэширование конфигурации для максимальной скорости в проде
php8.4 artisan config:cache
php8.4 artisan route:cache
php8.4 artisan view:cache
php8.4 artisan event:cache
```

### Шаг 4: Генерация официальных инвойсов
```bash
php8.4 artisan invoices:generate-custom
```

### Шаг 5: Выставление прав доступа
```bash
sudo chown -R www-data:www-data /var/www/forex/takeyourgoods.co.uk
sudo chmod -R 775 /var/www/forex/takeyourgoods.co.uk/storage
sudo chmod -R 775 /var/www/forex/takeyourgoods.co.uk/bootstrap/cache
sudo chmod -R 775 /var/www/forex/takeyourgoods.co.uk/database
sudo chmod 664 /var/www/forex/takeyourgoods.co.uk/database/database.sqlite
```

---

## 🔒 5. Выпуск бесплатного SSL-сертификата Let's Encrypt

```bash
sudo apt update && sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d takeyourgoods.co.uk -d www.takeyourgoods.co.uk
```

---

## ⏱️ 6. Настройка Cron (Планировщик Laravel)

Добавьте задачу в cron пользователя `www-data`:
```bash
sudo crontab -u www-data -e
```
Добавьте строку:
```cron
* * * * * cd /var/www/forex/takeyourgoods.co.uk && php8.4 artisan schedule:run >> /dev/null 2>&1
```

---

## 🚀 7. Скрипт автоматического обновления (Zero-Downtime deploy.sh)

Создайте в корне проекта `/var/www/forex/takeyourgoods.co.uk/deploy.sh`:

```bash
#!/bin/bash
set -e

echo "🚀 Starting Deployment for takeyourgoods.co.uk..."

cd /var/www/forex/takeyourgoods.co.uk

# Включение режима обслуживания
php8.4 artisan down || true

# Подтягивание свежего кода
git fetch origin main
git reset --hard origin/main

# Зависимости
composer install --no-dev --no-interaction --prefer-dist --optimize-autoloader
npm ci
npm run build

# База данных и кэш
php8.4 artisan migrate --force
php8.4 artisan optimize:clear
php8.4 artisan config:cache
php8.4 artisan route:cache
php8.4 artisan view:cache
php8.4 artisan event:cache

# Регенерация инвойсов
php8.4 artisan invoices:generate-custom

# Права
sudo chown -R www-data:www-data storage bootstrap/cache database
sudo chmod -R 775 storage bootstrap/cache database

# Выход из режима обслуживания
php8.4 artisan up

# Перезапуск PHP-FPM & Nginx
sudo systemctl reload php8.4-fpm
sudo systemctl reload nginx

echo "✅ Deployment completed successfully!"
```

Сделайте его исполняемым:
```bash
chmod +x /var/www/forex/takeyourgoods.co.uk/deploy.sh
```
