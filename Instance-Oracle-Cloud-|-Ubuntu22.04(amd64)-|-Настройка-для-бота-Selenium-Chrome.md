# Настройка Instance (VPS) Oracle Cloud под Ubuntu22.04(amd64) для бота Selenium Chrome

- [Настройка Instance (VPS) Oracle Cloud под Ubuntu22.04(amd64) для бота Selenium Chrome](#Настройкаinstance-vps-oracle-cloudпод-ubuntu22-04-amd64длябота-selenium-chrome)
  - [Первичная настройка](#Первичнаянастройка)
    - [Обновление и установка пакетов](#Обновлениеиустановкапакетов)
      - [Обновление](#Обновление)
      - [Установка](#Установка)
    - [Установка Oh My ZSH](#Установкаoh-my-zsh)
      - [Создание папки для загрузок](#Созданиепапкидлязагрузок)
      - [Переходим в папку  для загрузок](#Переходимвпапкудлязагрузок)
      - [Устанавливаем Oh My ZSH](#Устанавливаемoh-my-zsh)
  - [Установка и настройка пакетов для работы](#Установкаинастройкапакетовдляработы)
    - [Подготовка и установка Python3.11.3](#Подготовкаиустановкаpython3-11-3)
      - [Установка необходимых пакетов зависимостей Python3.11.3](#Установканеобходимыхпакетовзависимостейpython3-11-3)
      - [Установка Python3.11.3](#Установкаpython3-11-3)
        - [Скачиваем исходники](#Скачиваемисходники)
        - [Распакуйте архив и перейдите в директорию с исходным кодом](#Распакуйтеархивиперейдитевдиректориюсисходнымкодом)
        - [Скомпилируйте и установите Python 3.11.3](#Скомпилируйтеиустановитеpython-3-11-3)
        - [Проверяем версию установленого Python](#Проверяемверсиюустановленогоpython)
    - [Установка ChromeDriver (for Selenium)](#Установкаchromedriver-for-selenium)
      - [Переходим в папку  для загрузок](#Переходимвпапкудлязагрузок)
      - [Скачиваем архив с драйвером и распаковываем его](#Скачиваемархивсдрайверомираспаковываемего)
      - [Перемещаем бинарник в системную папку](#Перемещаембинарниквсистемнуюпапку)
      - [Меняем владельца на root](#Меняемвладельцанаroot)
      - [Делаем исполняем файл](#Делаемисполняемфайл)
    - [Установка Google Chrome](#Установкаgoogle-chrome)
      - [Переходим в папку  для загрузок](#Переходимвпапкудлязагрузок)
      - [Подготовка к установке](#Подготовкакустановке)
      - [Скачиваем Google Chrome](#Скачиваемgoogle-chrome)
      - [Устанавливаем пакет](#Устанавливаемпакет)
      - [Проверка установки](#Проверкаустановки)
  - [Пример запуска бота](#Примерзапускабота)


## Первичная настройка

### Обновление и установка пакетов

#### Обновление
```zsh
sudo apt update
```
#### Установка 
```zsh
sudo apt install -y vim tmux htop git curl wget unzip zip gcc build-essential make less zsh tar
```

### Установка Oh My ZSH

#### Создание папки для загрузок
```zsh
mkdir -p ~/downloads
```

#### Переходим в папку  для загрузок
```zsh
cd ~/downloads
```

#### Устанавливаем Oh My ZSH
```zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)""
```

## Установка и настройка пакетов для работы

### Подготовка и установка Python3.11.3

#### Установка необходимых пакетов зависимостей Python3.11.3
```zsh
sudo apt install -y build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev xz-utils tk-dev liblzma-dev
```

#### Установка Python3.11.3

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

##### Проверяем версию установленого Python
```zsh
python3.11 --version
```

### Установка ChromeDriver (for Selenium)

#### Переходим в папку  для загрузок
```zsh
cd ~/downloads
```

#### Скачиваем архив с драйвером и распаковываем его
```zsh
wget https://chromedriver.storage.googleapis.com/114.0.5735.16/chromedriver_linux64.zip
unzip chromedriver_linux64.zip
```

#### Перемещаем бинарник в системную папку
```zsh
sudo mv chromedriver /usr/local/bin/chromedriver
```

#### Меняем владельца на root
```zsh
sudo chown root:root /usr/local/bin/chromedriver
```

#### Делаем исполняем файл
```zsh
sudo chmod +x /usr/local/bin/chromedriver
```

### Установка Google Chrome

#### Переходим в папку  для загрузок
```zsh
cd ~/downloads
```

#### Подготовка к установке
```zsh
sudo apt update ;\
sudo apt install -y libappindicator1 fonts-liberation ;\
sudo apt install -f
```

#### Скачиваем Google Chrome
```sh
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
```

#### Устанавливаем пакет
```sh
sudo dpkg -i google-chrome*.deb
```

#### Проверка установки
```sh
google-chrome-stable -version
```


## Пример запуска бота
```python
from selenium.webdriver import Chrome
from selenium.webdriver.chrome.options import Options

chrome_options = Options()
chrome_options.add_argument('--headless')
chrome_options.add_argument('--no-sandbox')
chrome_options.add_argument('--disable-dev-shm-usage')

driver = Chrome(options=chrome_options)

driver.get('https://google.com/')

print(driver.title)
```