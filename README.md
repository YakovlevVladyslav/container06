# container06

IA2404 Yakovlev Vladyslav

## Цель работы

Научиться управлять взаимодействием нескольких контейнеров.

## Задание

Создать php приложение на базе двух контейнеров: nginx, php-fpm. Файлы docker-compose для решения лабораторной работы использовать запрещено!


## Выполнение

Создать репозиторий containers06 и скопировать его себе на компьютер.

В директории containers06 создать директорию mounts/site. В данную директорию перепишите сайт на php, созданный в рамках предмета по php.

Создать файл .gitignore в корне проекта и добавить в него строки:
```
# Ignore files and directories
mounts/site/*
```


Создайте в директории containers05 файл nginx/default.conf со следующим содержимым:
```
server {
    listen 80;
    server_name _;
    root /var/www/html;
    index index.php;
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    location ~ \.php$ {
        fastcgi_pass backend:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```
- server {} определяет один виртуальный сервер (nginx может хостить несколько серверов (сайтов) одновременно)

- server_name _; catch-all requests name, eсли нет совпадений с другими виртуальными серверами

- root /var/www/html; путь к файлам сайта на машине.

- index index.php; определяет файл по умолчанию, если вызвана папка (host/)

- location / {} Handles all requests to / and subpaths.

- try_files $uri $uri/ /index.php?$args; сначала попытаться найти
файл с именем $uri, если нет - попробовать найти папку именем $uri/,
если нет - перенаправить на /index.php?$args (сохраняя параметры запроса)

- location ~ \.php$ {} блок в котором nginx передает php файлы в интерпретатор

- fastcgi - PHP-FPM (FastCGI Process Manager) реализация интерпретатора под высоконагруженные сайты

- fastcgi_pass backend:9000; backend - имя хоста (докер контейнера), 
9000 - порт где PHP-FPM слушает

- fastcgi_index index.php; используется когда вызывается директория

- fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
строит путь к нужному файлу со скриптом

- include fastcgi_params; подгружает стандартные переменные 
(request method, query string, headers etc.)

### Запуск и тестирование

Создайте сеть internal для контейнеров.
```
docker network create internal
```

Создайте контейнер backend со следующими свойствами:

- на базе образа php:7.4-fpm;
- к контейнеру примонтирована директория mounts/site в /var/www/html;
- работает в сети internal.
```
docker run -d \
  --name backend \
  --network internal \
  -v "//$(pwd)/mounts/site:/var/www/html" \
  php:7.4-fpm
```
- --network internal подключает кнтейнер к созданной сети
- -v "$(pwd)/mounts/site:/var/www/html": пробрасывает файлы сайта внутрь контейнера. Изменения этих файлов внутри контейнера остаются на машине хосте.

Создайте контейнер frontend со следующими свойствами:

- на базе образа nginx:1.23-alpine;
- с примонтированной директорией mounts/site в /var/www/html;
- с примонтированным файлом nginx/default.conf в /etc/nginx/conf.d/default.conf;
- порт 80 контейнера проброшен на порт 80 хоста;
- работает в сети internal.
```
docker run -d \
  --name frontend \
  --network internal \
  -p 80:80 \
  -v "//$(pwd)/mounts/site:/var/www/html" \
  -v "//$(pwd)/nginx/default.conf:/etc/nginx/conf.d/default.conf" \
  nginx:1.23-alpine
```

Проверьте работу сайта в браузере, перейдя по адресу http://localhost.

## Проблемы

Для корректной работы команд запуска пришлось указать флаг // в Git Bash для предотвращения конвертации путей. 

## Выводы.


- Сетевая связность: Настроено взаимодействие контейнеров через общую сеть internal, что позволило использовать имя хоста backend вместо IP-адресов.

- Разделение ролей: Реализована связка Nginx (веб-сервер) и PHP-FPM (интерпретатор), где каждый контейнер выполняет свою узкую задачу.

- Общие данные: Использование volumes обеспечило доступ обоих контейнеров к исходному коду сайта в реальном времени.

## Контрольные вопросы:

1. Каким образом в данном примере контейнеры могут взаимодействовать друг с другом?

Контейнеры взаимодействуют через общую виртуальную сеть internal по протоколу TCP/IP. Nginx выступает в роли прокси-сервера: он принимает HTTP-запрос от пользователя и перенаправляет его в контейнер backend через протокол FastCGI на порт 9000.

2. Как видят контейнеры друг друга в рамках сети internal?

Благодаря встроенному в Docker DNS-серверу, контейнеры видят друг друга по их именам (параметр --name). В твоем случае Nginx находит PHP-интерпретатор по сетевому имени backend. Docker автоматически преобразует это имя во внутренний IP-адрес контейнера внутри сети internal.

3. Почему необходимо было переопределять конфигурацию nginx?
Выложите проект на GitHub.

Стандартная конфигурация Nginx настроена на отдачу простых HTML-файлов и "не знает" о существовании PHP-FPM. Мы переопределили её, чтобы:

- Указать Nginx передавать файлы с расширением .php на обработку в контейнер backend:9000.

- Задать правильный путь к файлам (root /var/www/html).

- Настроить try_files для корректной работы ссылок.