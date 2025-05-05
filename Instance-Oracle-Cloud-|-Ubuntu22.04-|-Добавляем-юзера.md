# 🧑‍💻 Добавление нового пользователя на VPS (Ubuntu 22.04, Oracle Cloud) с MacBook

## Содержание

- [1. Генерация SSH-ключей на macOS](#1-генерация-ssh-ключей-на-macos)
- [2. Добавление пользователя на сервер](#2-добавление-пользователя-на-сервер)
- [3. Назначение прав sudo](#3-назначение-прав-sudo)

---

## 1. Генерация SSH-ключей на macOS

1. Открой **Терминал**.
2. Выполни команду для генерации ключа:
   ```bash
   ssh-keygen -t rsa -b 2048 -f ~/.ssh/<key_name>
   ```
   > Пример: `ssh-keygen -t rsa -b 2048 -f ~/.ssh/oracle_key`
3. На запрос **passphrase** — просто нажми Enter (оставить пустым).
4. Появятся два файла:
   - Приватный ключ: `~/.ssh/<key_name>`
   - Публичный ключ: `~/.ssh/<key_name>.pub`
5. Скопируй содержимое публичного ключа:
   ```bash
   cat ~/.ssh/<key_name>.pub
   ```

---

## 2. Добавление пользователя на сервер

1. Подключись к серверу как пользователь `ubuntu`:
   ```bash
   ssh ubuntu@<your_server_ip>
   ```

2. Переключись в `root`:
   ```bash
   sudo su
   ```

3. Создай нового пользователя:
   ```bash
   useradd -m <new_user>
   ```

4. Создай папку `.ssh`:
   ```bash
   mkdir -p /home/<new_user>/.ssh
   ```

5. Добавь публичный ключ:
   ```bash
   echo "<public_key_contents>" > /home/<new_user>/.ssh/authorized_keys
   ```

6. Назначь права и владельца:
   ```bash
   chown -R <new_user>:<new_user> /home/<new_user>/.ssh
   chmod 700 /home/<new_user>/.ssh
   chmod 600 /home/<new_user>/.ssh/authorized_keys
   ```

---

## 3. Назначение прав sudo

1. Открой редактор:
   ```bash
   visudo
   ```

2. Добавь строку:
   ```
   <new_user> ALL=(ALL) NOPASSWD: ALL
   ```

3. Сохрани и выйди.

---

## 🔄 Перезапуск SSH сервиса

```bash
systemctl restart sshd
```
