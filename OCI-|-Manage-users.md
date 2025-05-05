# 🧑‍💻 Добавление (удаление) нового пользователя на VPS (OCI) с MacBook

## Генерация SSH-ключей на macOS (15.4.1 [24E263])

Создай файл скрипта `generate_ssh_key.sh`:
```bash
#!/bin/bash

KEY_NAME="$1"

if [[ -z "$KEY_NAME" ]]; then
    echo "Usage: $0 <key_name>"
    exit 1
fi

KEY_PATH="$HOME/.ssh/$KEY_NAME"

# Генерация ключа без passphrase
ssh-keygen -t ed25519 -f "$KEY_PATH" -N ""

# Проверка успешной генерации
if [[ -f "${KEY_PATH}.pub" ]]; then
    PUB_KEY_CONTENT=$(cat "${KEY_PATH}.pub")
    echo "$PUB_KEY_CONTENT" | pbcopy

    echo "✅ SSH-ключ успешно создан:"
    echo " - Приватный ключ: $KEY_PATH"
    echo " - Публичный ключ: ${KEY_PATH}.pub (скопирован в буфер обмена)"
    echo
    echo "📋 Публичный ключ:"
    echo "$PUB_KEY_CONTENT"
else
    echo "❌ Ошибка при создании SSH-ключа"
    exit 1
fi
```   

Делаешь его исполняемым:
```bash
chmod +x generate_ssh_key.sh
```

Использование:
```bash
./generate_ssh_key.sh key_name
```

Пример вывода:
```plain
~/Coding ·················································································· 01:47:04 
❯ ./generate_ssh_key.sh test

Generating public/private ed25519 key pair.
/Users/vld/.ssh/test already exists.
Overwrite (y/n)? y
Your identification has been saved in /Users/vld/.ssh/test
Your public key has been saved in /Users/vld/.ssh/test.pub
The key fingerprint is:
SHA256:HTrG2GW9PzXcIQI3An3T46FrGWOq3PnnEpKgS4 vld@MacBookPro
The key's randomart image is:
+--[ED25519 256]--+
|     .o+.o.oo.   |
|      ..++.+ ..  |
|        . X = .o |
|     . o O X . .o|
|    . . S + o +.+|
|   .   + o     o=|
|  E . . o .     o|
|   . . o + .   .o|
|      . ..+    .o|
+----[SHA256]-----+
✅ SSH-ключ успешно создан:
 - Приватный ключ: /Users/vld/.ssh/test
 - Публичный ключ: /Users/vld/.ssh/test.pub (скопирован в буфер обмена)

📋 Публичный ключ:
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINQGoK0oazo2wd3iBcm/ImTXFdb2zaF5okjhfJB+VVf7b vld@MacBookPro
```

---

# Универсальный скрипт `user_manage.sh` для Ubuntu 24.04 (OCI), который позволяет:

* ✅ Добавлять пользователя с SSH-ключом и правами `sudo`
* ❌ Удалять пользователя и очищать `sudoers`
* 👤 Выводит список юзеров

---

## 🧩 Скрипт: `user_manage.sh`

```bash
#!/bin/bash

ACTION="$1"
USERNAME="$2"
PUBKEY="$3"

SUDOERS_FILE="/etc/sudoers"
TMP_SUDOERS="/tmp/sudoers.tmp.$$"

function add_user() {
    if [[ -z "$USERNAME" || -z "$PUBKEY" ]]; then
        echo "Usage: $0 --add <username> \"<public_ssh_key>\""
        exit 1
    fi

    if id "$USERNAME" &>/dev/null; then
        echo "❌ Пользователь '$USERNAME' уже существует. Прерывание."
        exit 1
    fi

    useradd -m -s /bin/bash "$USERNAME"
    echo "✅ Создан пользователь '$USERNAME'"

    USER_HOME="/home/$USERNAME"
    SSH_DIR="$USER_HOME/.ssh"
    AUTH_KEYS="$SSH_DIR/authorized_keys"

    mkdir -p "$SSH_DIR"
    echo "$PUBKEY" > "$AUTH_KEYS"
    chown -R "$USERNAME:$USERNAME" "$SSH_DIR"
    chmod 700 "$SSH_DIR"
    chmod 600 "$AUTH_KEYS"

    echo "✅ Установлен публичный ключ для '$USERNAME'"

    echo "$USERNAME ALL=(ALL) NOPASSWD: ALL" | EDITOR='tee -a' visudo
    echo "✅ Добавлен в sudoers с NOPASSWD"

    echo "🎉 Готово: '$USERNAME' добавлен и настроен"
}

function remove_user() {
    if [[ -z "$USERNAME" ]]; then
        echo "Usage: $0 --remove <username>"
        exit 1
    fi

    if ! id "$USERNAME" &>/dev/null; then
        echo "❌ Пользователь '$USERNAME' не существует."
        exit 1
    fi

    userdel -r "$USERNAME" && echo "✅ Удалён пользователь '$USERNAME' и его домашняя директория"

    grep -v "^$USERNAME ALL=(ALL) NOPASSWD: ALL" "$SUDOERS_FILE" > "$TMP_SUDOERS"

    if visudo -c -f "$TMP_SUDOERS" &>/dev/null; then
        cp "$TMP_SUDOERS" "$SUDOERS_FILE"
        echo "✅ Строка sudo для '$USERNAME' удалена"
    else
        echo "❌ Ошибка в sudoers. Изменения не применены"
    fi

    rm -f "$TMP_SUDOERS"
    echo "🎯 Пользователь '$USERNAME' полностью удалён"
}

function list_users() {
    echo "📋 Список обычных пользователей (UID ≥ 1000):"
    while IFS=: read -r name _ uid _ _ _ _; do
        if [[ "$uid" -ge 1000 && "$name" != "nobody" ]]; then
            if grep -q "^$name ALL=(ALL)" "$SUDOERS_FILE"; then
                echo " - $name (sudo)"
            else
                echo " - $name"
            fi
        fi
    done < /etc/passwd
}

case "$ACTION" in
    --add)
        add_user
        ;;
    --remove)
        remove_user
        ;;
    --list)
        list_users
        ;;
    *)
        echo "Usage:"
        echo "  $0 --add <username> \"<public_ssh_key>\""
        echo "  $0 --remove <username>"
        echo "  $0 --list"
        exit 1
        ;;
esac
```

---

### ✅ Пример использования:

#### ➕ Добавление:

```bash
sudo bash user_manage.sh --add test_user "ssh-ed25519 AAAA... user@host"
```

#### ➖ Удаление:

```bash
sudo bash user_manage.sh --remove test_user
```

#### ➖ Список:

```bash
sudo bash user_manage.sh --list
```
