# Установка WireGuard VPN на Instance (VPS) Oracle Cloud Ubuntu22.04(amd64)

- [Установка WireGuard VPN на Instance (VPS) Oracle Cloud Ubuntu22.04(amd64)](#Установка-wireguard-vpn-на-instance-vps-oracle-cloud-ubuntu2204amd64)
  - [Первичная настройка](#Первичная-настройка)
  - [Настройка UFW](#Настройка-UFW)
  - [Установка Wireguard](#Установка-wireguard)
    - [Установка](#Установка)
    - [Настройка Wireguard-сервера](#Настройка-wireguard-сервера)
      - [Дериктории](#Дериктории)
      - [Скрипты-хелперы](#Скрипты-хелперы)
        - [PostUp](#Postup)
        - [PostDown](#Postdown)
        - [Делаем файлы исполняемыми](#Делаем-файлы-исполняемыми)
      - [Ключи](#Ключи)
      - [Конфиг](#Конфиг)
      - [Настраиваем IP форвардинг](#Настраиваем-ip-форвардинг)
  - [Настройка для Wireguard-клиента](#Настройка-для-wireguard-клиента)
    - [Ключ](#Ключ)
    - [Конфиг-сервер](#Конфиг-сервер)
      - [Ребут сервиса](#Ребут-сервиса)
    - [Конфиг-клиент](#Конфиг-клиент)
  - [QR Code для быстрого подключения с мобильного](#Qr-code-для-быстрого-подключения-с-мобильного)
  - [Настройка портов в Instance Oracle Cloud](#Настройка-портов-в-instance-oracle-cloud)


## Первичная настройка
Обновляем сервер:   
```sh
sudo apt update
```

Ставим зависимости:   
```sh
sudo apt install -y ufw vim
```

## Настройка UFW

Добавляем правило для ssh и порта 51820
```sh
sudo ufw allow ssh
sudo ufw allow 51820/udp
```

Включаем файрвол
```sh
sudo ufw enable
```

## Установка Wireguard
### Установка
Ставим `wireguard`:
```sh
sudo apt install -y wireguard
```

### Настройка Wireguard-сервера

#### Дериктории
Даём юзеру ubuntu доступ к папке `wireguard` и переходим в неё
```sh
sudo chmod 755 /etc/wireguard
sudo cd /etc/wireguard
```
Устанавливаем маску создания файлов
```sh
umask 077
```

#### Скрипты-хелперы
```sh
sudo mkdir ./helper
```

##### PostUp
```sh
sudo vim ./helper/nat-routing-add.sh
```
```bash 
#!/bin/bash
IPT="/sbin/iptables"

IN_FACE="ens3"                   # NIC connected to the internet
WG_FACE="wg0"                    # WG NIC
SUB_NET="10.0.0.1/24"          # WG IPv4 sub/net aka CIDR
WG_PORT="51820"                  # WG udp port

## IPv4 ##
$IPT -t nat -I POSTROUTING 1 -s $SUB_NET -o $IN_FACE -j MASQUERADE
$IPT -I INPUT 1 -i $WG_FACE -j ACCEPT
$IPT -I FORWARD 1 -i $IN_FACE -o $WG_FACE -j ACCEPT
$IPT -I FORWARD 1 -i $WG_FACE -o $IN_FACE -j ACCEPT
$IPT -I INPUT 1 -i $IN_FACE -p udp --dport $WG_PORT -j ACCEPT
```

##### PostDown
```sh
sudo vim ./helper/nat-routing-remove.sh
```
```bash
#!/bin/bash
IPT="/sbin/iptables"

IN_FACE="ens3"                   # NIC connected to the internet
WG_FACE="wg0"                    # WG NIC
SUB_NET="10.0.0.1/24"          # WG IPv4 sub/net aka CIDR
WG_PORT="51820"                  # WG udp port

# IPv4 rules #
$IPT -t nat -D POSTROUTING -s $SUB_NET -o $IN_FACE -j MASQUERADE
$IPT -D INPUT -i $WG_FACE -j ACCEPT
$IPT -D FORWARD -i $IN_FACE -o $WG_FACE -j ACCEPT
$IPT -D FORWARD -i $WG_FACE -o $IN_FACE -j ACCEPT
$IPT -D INPUT -i $IN_FACE -p udp --dport $WG_PORT -j ACCEPT
```

##### Делаем файлы исполняемыми
```sh
sudo chmod +x /etc/wireguard/helper/{nat-routing-remove.sh,nat-routing-add.sh}
```

#### Ключи
Генерим ключи сервера:
```sh
sudo wg genkey | sudo tee privatekey | sudo wg pubkey | sudo tee publickey
```

Ставим права на приватный ключ:
```sh
sudo chmod 600 ./privatekey
```

#### Конфиг
Создаём конфиг сервера:
```sh
sudo vim ./wg0.conf
```

```ini
[Interface]
PrivateKey=<server_privatekey>
Address=10.0.0.1/24
ListenPort=51820
SaveConfig=false
PostUp=/etc/wireguard/helper/nat-routing-add.sh
PostDown=/etc/wireguard/helper/nat-routing-remove.sh
```
Вставляем вместо `<server_privatekey>` содержимое файла `/etc/wireguard/privatekey`
```sh
sudo sed -i 's|<server_privatekey>|'"$(sudo cat /etc/wireguard/privatekey | sed 's/[\/&]/\\&/g')"'|' /etc/wireguard/wg0.conf
```

#### Настраиваем IP форвардинг
В файле `/etc/sysctl.conf` разкоментировать строку `net.ipv4.ip_forward=1`

Перезагружаем параметры ядра, после изменения файла конфигурации ядра
```sh
sudo sysctl -p
```

Включаем wireguard:
```sh
sudo wg-quick up wg0
```

## Настройка для Wireguard-клиента
Создаём папку для настроек юзера
```sh
sudo mkdir ./<user_name>
```
### Ключ
Создаём ключи юзера:
```sh
sudo wg genkey | sudo tee ./<user_name>/privatekey | sudo wg pubkey | sudo tee ./<user_name>/publickey
```

### Конфиг-сервер
Добавляем в конфиг сервера клиента:
```sh
sudo vim ./wg0.conf
```
```ini
[Peer]
PublicKey=<user_publickey>
AllowedIPs=10.0.0.2/32
```
* `<user_publickey>`  - заменяем на содержимое файла `/etc/wireguard/<user_name>/publickey`

#### Ребут сервиса
Перезагружаем `systemd` сервис с wireguard:
```sh
sudo systemctl restart wg-quick@wg0
```

### Конфиг-клиент
Создаем файл конфигурации для передачи на устройство, с которого будем подключаться
```sh
sudo vim /etc/wireguard/<user_name>/user_wb.conf
```

```ini
[Interface]
PrivateKey=<user_privatekey>
Address=10.0.0.2/32

[Peer]
PublicKey=<server_publickey>
Endpoint=<server_ip>:51820
AllowedIPs=0.0.0.0/0
```
* `<user_privatekey>` заменяем на приватный ключ клиента, то есть содержимое файла `/etc/wireguard/<user_name>/privatekey` на сервере
* `<server_publickey>` заменяем на публичный ключ сервера, то есть на содержимое файла `/etc/wireguard/publickey` на сервере
   ```sh
   sudo sed -i 's|< server_publickey >|'"$(sudo cat /etc/wireguard/publickey | sed 's/[\/&]/\\&/g')"'|' /etc/wireguard/<user_name>/user_wb.conf
   ```
* `<server_ip>` заменяем на IP сервера

***

## QR Code для быстрого подключения с мобильного
Устанавливаем `qrencode`
```sh
sudo apt install -y qrencode
```

Генерируем QR 
```sh
sudo qrencode -t ansiutf8 -r /etc/wireguard/samsuka/client.conf
```

## Настройка портов в Instance Oracle Cloud
Открытые 22 и 51820 порты
![Открытые 22 и 51820 порты](https://user-images.githubusercontent.com/37048171/156940942-5a7b00eb-aa9e-4965-ae74-e5cb28a119e5.png)
Корректная настройка 51820 порта
![Корректная настройка 51820 порта](https://user-images.githubusercontent.com/37048171/156941125-0c90a55f-d093-4f59-a815-2bdc9cfd41a3.png)
