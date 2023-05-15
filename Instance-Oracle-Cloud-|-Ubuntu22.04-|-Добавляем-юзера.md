# Добавляем юзера на VPS c Ubuntu22.04 (Instance Oracle Cloud)

- [Добавляем юзера на VPS c Ubuntu22.04 (Instance Oracle Cloud)](#Добавляем-юзера-на-vps-c-ubuntu22-04-instance-oracle-cloud)
    - [Генерируем SSH пару ключей (на Windows).](#Генерируем-ssh-пару-ключей-на-windows)
    - [Добавляем юзера в Instance.](#Добавляем-юзера-в-instance)


### Генерируем SSH пару ключей (на Windows).
1. Открываем `PuTTYgen`. *Parameters: RSA 2048*
2. Жмякаем `Generate`.
3. Двигаем мышей в поле `Key`.
4. Пишем комент для ключа в поле `Key comment`.
5. Оставляем `Key passphrase` пустым.
6. Жмякаем `Save private key`.
7. Жмякаем `Yes` в окне.
8. Копируем всё из поля `Public key for pasting...` в новый файл `auth_key.pub`.
### Добавляем юзера в Instance.
1. Логинимся под юзером `ubuntu`
2. Входим в рут 
```
sudo su
```
3. Создаем юзера 
```
useradd -m <new_user>
```
4. Создаем `.ssh` папку в домашней директории нового юзера 
```
mkdir -p /home/<new_user>/.ssh
```
5. Компируем SSH публичный ключ 
```
echo <public_key> > /home/<new_user>/.ssh/authorized_keys
```
6. Меняем владельца и директорию для папки `.ssh` 
```
chown -vR <new_user>:<new_user> /home/<new_user>/.ssh
```
7. Для включения sudo прав новому пользователю, с помощью `visudo` редактируем **/etc/sudoers** файл 
```
sudo visudo -f /etc/sudoers
```
8. В файле **/etc/sudoers** ищем `%<username> ALL=(ALL) NOPASSWD: ALL`  
9. Добавляем следующую строку непосредственно после предыдущей строки `%<new_user> ALL=(ALL) NOPASSWD: ALL`
10. Перезапускаем `sshd` сервис 
```
/usr/sbin/service sshd restart
```