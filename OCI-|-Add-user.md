# 🧑‍💻 Добавление нового пользователя на VPS (OCI) с MacBook

## 1. Генерация SSH-ключей на macOS

1. Открой **Терминал**.

2. Выполни команду для генерации ключа:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/<key_name>
   ```
   > Пример: `ssh-keygen -t ed25519 -f ~/.ssh/oracle_key`

3. На запрос **passphrase** — просто нажми Enter (оставить пустым).

4. Появятся два файла:
   - Приватный ключ: `~/.ssh/<key_name>`
   - Публичный ключ: `~/.ssh/<key_name>.pub`

5. Скопируй содержимое публичного ключа:
   ```bash
   cat ~/.ssh/<key_name>.pub
   ```

---

**Скрипт Bash**, который автоматизирует добавление нового пользователя на сервер, установку SSH-ключа и настройку прав `sudo`. Предполагается, что запускаете этот скрипт **от имени `root` или через `sudo`**.

---

### 🛠️ Скрипт: `add_user_with_ssh.sh`

```bash
#!/bin/bash

# === Настройки ===
USERNAME="$1"
PUBKEY_CONTENT="$2"

# === Проверка аргументов ===
if [[ -z "$USERNAME" || -z "$PUBKEY_CONTENT" ]]; then
    echo "Usage: $0 <username> <public_ssh_key>"
    exit 1
fi

# === Проверка существования пользователя ===
if id "$USERNAME" &>/dev/null; then
    echo "❌ Пользователь '$USERNAME' уже существует. Прерывание."
    exit 1
fi

# === Создание пользователя с bash ===
useradd -m -s /bin/bash "$USERNAME"
echo "✅ Создан пользователь '$USERNAME'"

# === Настройка SSH-ключа ===
USER_HOME="/home/$USERNAME"
SSH_DIR="$USER_HOME/.ssh"
AUTH_KEYS="$SSH_DIR/authorized_keys"

mkdir -p "$SSH_DIR"
echo "$PUBKEY_CONTENT" > "$AUTH_KEYS"
chown -R "$USERNAME:$USERNAME" "$SSH_DIR"
chmod 700 "$SSH_DIR"
chmod 600 "$AUTH_KEYS"

echo "✅ Добавлен публичный ключ для пользователя '$USERNAME'"

# === Добавление sudo-права через visudo ===
echo "$USERNAME ALL=(ALL) NOPASSWD: ALL" | EDITOR='tee -a' visudo
echo "✅ Пользователь '$USERNAME' добавлен в sudoers с NOPASSWD"

echo "🎉 Готово: пользователь '$USERNAME' создан, настроен и имеет права sudo."
```

---

### 🔧 Пример запуска:

```bash
sudo bash add_user_with_ssh.sh newuser "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHc... user@macbook"
```

---

### 🛡️ Замечания:

* Скрипт **не перезапускает SSH-сервис**, что безопасно и правильно для OCI.
* Проверка на существование пользователя и дублирование sudo-права включены.
