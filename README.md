# Docker

```sh
docker build -t hw3 .
docker run --rm -p 127.0.0.1:8080:8000 -e GREETING=привет hw3
curl localhost:8080
curl -X POST localhost:8080/increment
```

Счетчик увеличился с 0 до 1, привет вывелся, логи:

```text
2026-11-22 20:12:37,785 listening port=8000 storage=sqlite
2026-11-22 20:12:53,819 http 192.168.215.1 "GET / HTTP/1.1" 200 -
2026-11-22 20:12:59,862 http 192.168.215.1 "POST /increment HTTP/1.1" 200 -
```

# Compose

```sh
cp .env.example .env
docker compose up -d
curl -X POST localhost:8080/increment
docker compose down
docker compose up -d
curl localhost:8080
```

APP_PORT=8080 и GREETING=привет настраиваются в .env

После POST получили count: 1; новый пересозданный контейнер вернул то же самое, т.к. бд сохранилась в sqlite-data
