# Лабораторная работа на примере готового образа Nginx в Docker

## 1. Проверить Docker

- Получить версию установленного у вас Docker

![docker version]![alt text](<labworks/Docker/images/1Ngnix/img/docker.png.png>)

## 2. Подготовка Docker (чтобы начать работать с "чистого листа")

1. Остановить все запущенные контейнеры
2. Удалить все остановленные контейнеры
3. Удалить все неиспользуемые образы

`docker ps -a`

![docker ps -a]![alt text](<images/1Ngnix/img/Снимок экрана 2026-12-15 150314.png>)

## 3. Получение готового образа Nginx

1. Поиск и получение готового образа на Docker Hub
2. Создание и запуск контейнера из полученного образа
3. Проверка состояния приложения из Docker-контейнера
4. Управление контейнером

- Получить, создать и запустить Nginx

`docker run -d --name my-nginx -p 81:80 nginx`

- Показать загруженный на ваш компьютер образ

`docker images`

![docker run -d --name my-nginx -p 81:80 nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 150505.png>)

- Получить информацию по загруженному образу:

`docker inspect nginx`

![docker inspect nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 150834.png>)

![docker inspect nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 150847.png>)

- Если нужно создать ещё один контейнер из этого образа, то:

`docker run -d --name nginx-my -p 82:80 nginx`

![docker run -d --name nginx-my -p 82:80 nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 151125.png>)

## 4. Проверить работу контейнера

- Показать наличие загруженного файла образа

`docker images`

![docker images][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 151230.png>)

## 5. Управление контейнером

- Показать состояние всех контейнеров

`docker ps -a`

![docker ps -a][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 151335.png>)

- Показать подробности о контейнере

`docker inspect my-nginx`

![docker inspect my-nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 151724.png>)

![docker inspect my-nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 151745.png>)

![docker inspect my-nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 151758.png>)

![docker inspect my-nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 151821.png>)

![docker inspect my-nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 151833.png>)

- Получить лог контейнера

`docker logs my-nginx`

![docker logs my-nginx][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 152110.png>)

- Приложений внутри Docker-контейнера:

`htop`

![htop][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 152234.png>)

`cmatrix`

![cmatrix][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 152352.png>)

`hollywood`

![hollywood][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 153150.png>)

- Файл index.html

![indexhtml][alt text](<labworks/Docker/images/1Ngnix/img/Снимок экрана 2026-12-15 153457.png>)