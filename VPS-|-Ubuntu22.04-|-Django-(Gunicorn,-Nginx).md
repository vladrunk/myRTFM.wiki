# Django (Gunicorn, Nginx) на VPS с Ubuntu22.04

- [Django (Gunicorn, Nginx) на VPS с Ubuntu22.04](#Django-gunicorn,-nginx-на-vps-с-ubuntu2204)
  - [Первичная настройка](#Первичная-настройка)
    - [Удаляем Apache](#Удаляем-apache)
    - [Установка начальных пакетов](#Установка-начальных-пакетов)
    - [Создаем юзера `www`](#Создаем-юзера-www)
  - [Установка Python](#Установка-python)
  - [Настройка nginx](#Настройка-nginx)
  - [Деплой сайта Django с Github](#Деплой-сайта-django-с-github)
  - [Настройка gunicorn](#Настройка-gunicorn)
  - [Установка SSL от Let's Encrypt (нужно перепроверить инструкцию)](#Установка-ssl-от-let's-encrypt-нужно-перепроверить-инструкцию)


## Первичная настройка

### Удаляем Apache
Останавливаем сервис `apache2` и удаляем все его пакеты
```sh
service apache2 stop; \
apt purge apache2*;
```

Проверяем что `apache2` удален   
```sh
apt list --installed  | grep 'apache'
```

### Установка начальных пакетов   

Обновляем и устанавливаем пакеты
```sh
apt update ; \
apt install -y zsh vim tmux htop git curl wget unzip zip gcc redis-server nginx supervisor
```

Устанавливаем `oh-my-zsh`
```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)""
```

### Создаем юзера `www`
Создаем пользователя `www` с `sudo` и ставим ему `zsh` по умлч
```sh
useradd -m www;\
passwd www;\
usermod -aG sudo www;\
chsh -s $(which zsh) www
```

## Установка Python 

Установка необходимых пакетов зависимостей Python3.11.3
```sh
sudo apt install -y build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev xz-utils tk-dev liblzma-dev
```

Скачиваем исходники
```sh
wget https://www.python.org/ftp/python/3.11.3/Python-3.11.3.tar.xz
```

Распакуем архив и перейдём в директорию с исходным кодом
```sh
tar -xJf Python-3.11.3.tar.xz ;\
cd Python-3.11.3
```

Скомпилируем и установим Python 3.11.3
```sh
./configure --enable-optimizations
make -j $(nproc)
sudo make altinstall
```
* `./configure --enable-optimizations` настраивает сборку Python с использованием оптимизаций, которые могут повысить производительность.
* `make -j $(nproc)` компилирует Python 3.11.3. Опция -j указывает на использование нескольких ядер процессора для ускорения сборки.
* `sudo make altinstall` устанавливает Python 3.11.3 в систему, не заменяя предыдущую версию Python (если она была установлена).

Проверяем версию установленого Python
```sh
python3.11 --version
```

## Настройка nginx
Удаляем дефолтные настройки `nginx`
```sh
sudo rm -rf /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
```

Создаем католог с проектом
```sh
sudo mkdir -p /usr/code/site
```

Меняем группу каталога на группу нашего юзера и даём права на запись
```sh
sudo chgrp -hR www /usr/code ; \
sudo chmod -R g+rw /usr/code
```

Создаем католог с настройками `nginx` для нашего сайта
```sh
mkdir /usr/code/site/nginx
```

Создаем файл с настройками `nginx` для нашего сайта
```sh
touch /usr/code/site/nginx/vladrunk_tech.conf
```
Содержимое файла `vladrunk_tech.conf`
```nginx
server {
    listen 80;
    server_name vladrunk.tech www.vladrunk.tech;
    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /usr/code/site/src/;
    }
    location /media/ {
        root /usr/code/site/src/;
    }
    location / {
        include proxy_params;
        proxy_pass http://unix:/usr/code/site/gunicorn/gunicorn.sock;
    }
}
```

Создаем ссылку на наш конфиг сайта для `nginx`
```sh
sudo ln -s /usr/code/site/nginx/vladrunk_tech.conf /etc/nginx/sites-enabled/
```
   
## Деплой сайта Django с Github

Переходим в каталог с сайтом
```sh
cd /usr/code/site/
```

Клонируем наш реп с _github_
```sh
git clone https://github.com/vladrunk/ResumeProject.git
```

Переименовываем католог с нашим сайтом и переходим в него
```sh
sudo mv ResumeProject src/ ; \
cd src
```

Создаем вирт. окружение `Python`
```sh
python3.11 -m venv env
```

Активируем вирт. окружение `Python`
```sh
. ./env/bin/activate
```

Обновляем `pip`
```sh
pip install -U pip
```

Ставим пакеты с файла `requirements.txt`
```sh
pip install -r requirements.txt
```

Добавляем переменную окружения для **DJANGO** (значение, разумеется, рандомное) и перегружаем оболчку
```sh
sudo sed -i '$a export DJANGO_SECRET="your-secret-key"' ~/.zshrc ; \
. ~/.zshrc
```

Создаем миграции
```sh
python manage.py makemigrations main_page
```

Применяем миграции
```sh
python manage.py migrate
```

Собираем статику
```sh
python manage.py collectstatic
```

## Настройка gunicorn

Создаем каталоги для `gunicorn`
```sh
mkdir /usr/code/site/systemd ; \
mkdir /usr/code/site/gunicorn
```

Создаем файлы с настройками для `gunicorn`
```sh
touch /usr/code/site/systemd/gunicorn.service ; \
touch /usr/code/site/gunicorn/empty
```

Прописываем в файл `nano /usr/code/site/systemd/gunicorn.service` с настройками нашего сайта 
```ini
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
Environment=DJANGO_SECRET=your_secret_django_key
User=www
Group=www
WorkingDirectory=/usr/code/site/src
ExecStart=/usr/code/site/src/env/bin/gunicorn \
        --workers 3 \
        --bind unix:/usr/code/site/gunicorn/gunicorn.sock ResumeProject.wsgi:application  \
        --access-logfile /usr/code/site/gunicorn/access.log \
        --error-logfile /usr/code/site/gunicorn/error.log
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Перезагружаем демонов, активируем `gunicorn` и запускаем его, после чего рестартим `nginx`
```sh
sudo systemctl daemon-reload ;\
sudo systemctl enable /usr/code/site/systemd/gunicorn.service ;\
sudo systemctl start gunicorn.service ;\
sudo service nginx restart
```

## Установка SSL от Let's Encrypt (нужно перепроверить инструкцию)

Ставим доп. пакеты, репозиторий, обновляем `apt`, устанавливаем `certbot` и плагин для работы с `nginx`, и запускаем получение сертификата
```sh
sudo apt install software-properties-common ;\
sudo add-apt-repository ppa:certbot/certbot ;\
sudo apt update ;\
sudo apt install certbot python3-certbot-nginx ;\
sudo certbot --nginx -m your-email -d your-domain,your-www-domain
```