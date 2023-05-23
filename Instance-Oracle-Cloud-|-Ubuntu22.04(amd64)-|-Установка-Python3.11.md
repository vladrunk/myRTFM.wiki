# Установка Python3.11 на Instance (VPS) Oracle Cloud под Ubuntu22.04(amd64)

- [Установка Python3.11 на Instance (VPS) Oracle Cloud под Ubuntu22.04(amd64)](#Установка-Python311-на-Instance-VPS-Oracle-Cloud-под-Ubuntu2204amd64)
  - [Установка необходимых пакетов зависимостей Python3.11.3](#Установка-необходимых-пакетов-зависимостей-python3113)
  - [Установка Python3.11.3](#Установка-python3113)
    - [Скачиваем исходники](#Скачиваем-исходники)
    - [Распакуйте архив и перейдите в директорию с исходным кодом](#Распакуйте-архив-и-перейдите-в-директорию-с-исходным-кодом)
    - [Скомпилируйте и установите Python 3.11.3](#Скомпилируйте-и-установите-python-3113)
  - [Проверяем версию установленного Python](#Проверяем-версию-установленного-python)

### Установка необходимых пакетов зависимостей Python3.11.3
```zsh
sudo apt install -y tar wget make build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev xz-utils tk-dev liblzma-dev
```

### Установка Python3.11.3

##### Скачиваем исходники
```zsh
wget https://www.python.org/ftp/python/3.11.3/Python-3.11.3.tar.xz
```

##### Распакуйте архив и перейдите в директорию с исходным кодом
```zsh
tar -xJf Python-3.11.3.tar.xz ;\
cd Python-3.11.3
```

##### Скомпилируйте и установите Python 3.11.3
```zsh
./configure --enable-optimizations
make -j $(nproc)
sudo make altinstall
```
* `./configure --enable-optimizations` настраивает сборку Python с использованием оптимизаций, которые могут повысить производительность.
* `make -j $(nproc)` компилирует Python 3.11.3. Опция -j указывает на использование нескольких ядер процессора для ускорения сборки.
* `sudo make altinstall` устанавливает Python 3.11.3 в систему, не заменяя предыдущую версию Python (если она была установлена).

### Проверяем версию установленного Python
```zsh
python3.11 --version
```
