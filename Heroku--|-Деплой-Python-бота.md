# Деплой Python бота на Heroku

- [Деплой Python бота на Heroku](#Деплой-python-бота-на-heroku)
  - [Содержимое проекта](#Содержимое-проекта)
    - [Содержимое файлов](#Содержимое-файлов)
      - [requirements.txt](#Requirementstxt)
      - [runtime.txt](#Runtimetxt)
      - [Procfile](#Procfile)
  - [Деплой](#Деплой)


## Содержимое проекта
Твой проект должен содержать эти файлы (**обязательно**):
```
requirements.txt   
runtime.txt   
Procfile   
```

### Содержимое файлов
#### requirements.txt
Файл заполняется командой
```sh
pip freeze > requirements.txt
```
#### runtime.txt
```txt
python-3.11.3
```
Список версий [здесь](https://devcenter.heroku.com/articles/python-support#specifying-a-python-version)
#### Procfile
```
worker: python3 main.py
```
* `python3` команда, которой запускается бот   
* `main.py` файл, в котором содержится
    ```python
    if __name__ == '__main__':
        ...
    ```
## Деплой
1. Входим на сайт Heroku
2. New -> Create new app
3. Вводим "**App name**"
4. Выбираем регион "**Europe**"
5. Жмякаем "**Create app**"
6. Подключаем **GitHub**
7. Выбираем репозиторий
8. Жмякаем "**Deploy Branch**"
9. В **Heroku CLI**:
* Входим в аккаунт
    ```sh
    heroku login
    ```
* Запускаем бота
    ```sh
    heroku ps:scale worker=1 -a "your-app-name-on-heroku-from-point-3"
    ```