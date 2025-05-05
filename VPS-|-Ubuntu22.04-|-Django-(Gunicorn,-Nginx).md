**bash-скрипт для автоматизации деплоя Django-проекта** на Ubuntu 24.04 с использованием `uv`, `Gunicorn`, `Nginx` и `Let's Encrypt`. Скрипт предполагает, что у вас есть репозиторий Django-проекта с рабочим `requirements.txt` и поддержкой `.env`.

> ⚠️ Настройки вроде домена, email и названия проекта указываются в начале скрипта для простоты правки.

---

### 🔧 `deploy.sh`

```bash
#!/bin/bash

set -e

# === ПЕРЕМЕННЫЕ ===
PROJECT_NAME="ResumeProject"
DOMAIN="vladrunk.tech"
EMAIL="your@email.com"
GIT_REPO="https://github.com/vladrunk/ResumeProject.git"
APP_DIR="/usr/code/site"
USER_NAME="www"
PYTHON_VERSION="3.11"  # Для справки, uv сам управляет окружением

# === ФУНКЦИИ ===
install_base_packages() {
    echo ">>> Установка базовых пакетов"
    sudo apt update && sudo apt install -y \
        zsh vim tmux git curl wget unzip zip \
        build-essential nginx redis-server \
        software-properties-common supervisor
}

create_user() {
    echo ">>> Создание пользователя $USER_NAME"
    if ! id "$USER_NAME" >/dev/null 2>&1; then
        sudo useradd -m -s $(which zsh) "$USER_NAME"
        sudo passwd "$USER_NAME"
        sudo usermod -aG sudo "$USER_NAME"
    fi
}

install_uv() {
    echo ">>> Установка uv"
    curl -Ls https://astral.sh/uv/install.sh | bash
    echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.zshrc
    export PATH="$HOME/.cargo/bin:$PATH"
}

clone_project() {
    echo ">>> Клонирование репозитория"
    sudo mkdir -p "$APP_DIR"
    sudo chown -R "$USER_NAME:$USER_NAME" "$APP_DIR"
    cd "$APP_DIR"
    sudo -u "$USER_NAME" git clone "$GIT_REPO" src
}

setup_virtualenv_and_requirements() {
    echo ">>> Настройка виртуального окружения и установка зависимостей"
    cd "$APP_DIR/src"
    sudo -u "$USER_NAME" ~/.cargo/bin/uv venv env
    source env/bin/activate
    ~/.cargo/bin/uv pip install -r requirements.txt
}

setup_env_file() {
    echo ">>> Создание .env файла"
    cat <<EOF | sudo -u "$USER_NAME" tee "$APP_DIR/src/.env"
DJANGO_SECRET=$(openssl rand -hex 32)
DEBUG=False
ALLOWED_HOSTS=$DOMAIN,www.$DOMAIN
EOF
}

run_migrations_and_collectstatic() {
    echo ">>> Миграции и сбор статики"
    cd "$APP_DIR/src"
    source env/bin/activate
    python manage.py migrate
    python manage.py collectstatic --noinput
}

configure_gunicorn_service() {
    echo ">>> Настройка systemd-сервиса gunicorn"
    sudo mkdir -p "$APP_DIR/gunicorn"
    sudo chown "$USER_NAME:$USER_NAME" -R "$APP_DIR/gunicorn"

    sudo tee /etc/systemd/system/gunicorn.service > /dev/null <<EOF
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=$USER_NAME
Group=$USER_NAME
EnvironmentFile=$APP_DIR/src/.env
WorkingDirectory=$APP_DIR/src
ExecStart=$APP_DIR/src/env/bin/gunicorn \\
    --workers 3 \\
    --bind unix:$APP_DIR/gunicorn/gunicorn.sock \\
    --access-logfile $APP_DIR/gunicorn/access.log \\
    --error-logfile $APP_DIR/gunicorn/error.log \\
    $PROJECT_NAME.wsgi:application
Restart=always

[Install]
WantedBy=multi-user.target
EOF

    sudo systemctl daemon-reload
    sudo systemctl enable gunicorn
    sudo systemctl start gunicorn
}

configure_nginx() {
    echo ">>> Настройка Nginx"
    sudo rm -f /etc/nginx/sites-enabled/default
    sudo tee /etc/nginx/sites-available/$DOMAIN > /dev/null <<EOF
server {
    listen 80;
    server_name $DOMAIN www.$DOMAIN;

    location = /favicon.ico { access_log off; log_not_found off; }

    location /static/ {
        root $APP_DIR/src/;
    }

    location /media/ {
        root $APP_DIR/src/;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:$APP_DIR/gunicorn/gunicorn.sock;
    }
}
EOF
    sudo ln -sf /etc/nginx/sites-available/$DOMAIN /etc/nginx/sites-enabled/
    sudo nginx -t && sudo systemctl restart nginx
}

setup_ssl() {
    echo ">>> Получение сертификата Let's Encrypt"
    sudo apt install -y certbot python3-certbot-nginx
    sudo certbot --nginx -d $DOMAIN -d www.$DOMAIN --agree-tos -m $EMAIL --redirect
    sudo certbot renew --dry-run
}

# === ВЫПОЛНЕНИЕ ===
install_base_packages
create_user
install_uv
clone_project
setup_virtualenv_and_requirements
setup_env_file
run_migrations_and_collectstatic
configure_gunicorn_service
configure_nginx
setup_ssl

echo ">>> Деплой завершён. Сайт должен быть доступен по https://$DOMAIN"
```

---

## 📌 Как использовать

1. Скопируйте скрипт в файл: `deploy.sh`
2. Дайте права на выполнение:

   ```bash
   chmod +x deploy.sh
   ```
3. Запустите:

   ```bash
   ./deploy.sh
   ```
