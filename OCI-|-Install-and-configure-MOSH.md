### 🖥 На **локальной машине (клиент)**:
```bash
brew install mosh
```

---

### 🖥 На **удалённом сервере**:
```bash
sudo apt update && sudo apt install mosh locales ufw -y
```

Убедись, что у тебя установлены локали UTF-8 (обязательно для mosh!):
```bash
sudo locale-gen en_US.UTF-8
sudo update-locale LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
```

---

## 🔐 Настройка фаервола

**Открыть UDP-порты:**  
`mosh` использует порты **60000–61000/UDP**.

#### Для `ufw` (на сервере):
Добавить в правила ssh (обязательно!) и udp (с портами): 
```bash
sudo ufw allow ssh
sudo ufw allow 60000:61000/udp
```

Активировать фаервол: 
```bash
sudo ufw enable
```

Просмотр статуса: 
```bash
sudo ufw status verbose
```

#### В облаке (OCI, AWS, GCP):
Настрой правила входящего трафика:
- Протокол: `UDP`
- Порты: `60000-61000`
- Источник: `0.0.0.0/0` (или только IP клиента)

<details>
<summary>Нажмите, чтобы развернуть скриншоты для OCI</summary>

1) В `Details` твоего `Instances` кликай по твоему `Virtual cloud network`
![telegram-cloud-photo-size-2-5244706297859929854-y](https://github.com/user-attachments/assets/ad538796-8e98-43db-8819-3c865c3180b5)

2) Переходи на вкладку `Security`
![telegram-cloud-photo-size-2-5244706297859929918-y](https://github.com/user-attachments/assets/7c321faa-ac99-45ef-825c-ed084800e003)

3) Кликай по `Default Security List for твоё_имя_vcn`
![telegram-cloud-photo-size-2-5244706297859929920-y](https://github.com/user-attachments/assets/911248ae-8bd6-4681-a06d-af1b452fc583)

4) В вкладке `Security Rules` клика по `Add Ingress Rules`
![telegram-cloud-photo-size-2-5244706297859929921-y](https://github.com/user-attachments/assets/b43ba488-4588-42e0-bd5f-2486e9e835e8)

5) Заполни поля как на скриншоте и жми `Add Ingress Rules`   
Source type: `CIDR`   
Source CIDR: `0.0.0.0/0`   
IP Protocol: `UDP`   
Destination Port Range: `60000-61000`   
Description: `mosh`   
![telegram-cloud-photo-size-2-5244706297859929936-y](https://github.com/user-attachments/assets/ed5429ec-46bc-47fc-9b09-6d3e9eddb0cb)

</details>   

Перезагрузи `Instances`

---

## 🚀 Использование

### Стандартное подключение:
```bash
mosh user@hostname
```

### С указанием SSH-ключа:
```bash
mosh --ssh="ssh -i /path/to/key" user@hostname
```

### Пример:
```bash
mosh --ssh="ssh -i ~/servers/prod.key" ubuntu@192.0.2.100
```

---

## 📌 Примеры полезных флагов

- `--ssh="..."` — задаёт свою команду SSH
- `--predict=always` — минимальная задержка ввода, даже в медленной сети
- `--port=60000` — можно задать конкретный UDP порт
- `--no-init` — отключить сброс терминала при подключении (редко нужно)

---

## ⚠️ Ограничения

- Требует UTF-8 локали
- Не передаёт X11, SCP, порт-форвардинг (в отличие от SSH)
- UDP должен быть открыт (иначе — ищи альтернативы, как Eternal Terminal)