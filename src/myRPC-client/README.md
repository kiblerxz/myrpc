# myRPC-client

## Как установить

1. Перейдите в каталог `./libmysyslog` и соберите/установите библиотеку (см. его `README.md`).
2. Сборка клиента:

```bash
gcc myRPC-client.c -o myRPC-client -lmysyslog
```

## Как использовать

```bash
./myRPC-client -c "command" -h host_IP -p port [--stream|--dgram]
```

**Параметры:**

* `-c, --command` — команда Bash, которую нужно выполнить на сервере.
* `-h, --host` — IP-адрес или имя хоста сервера.
* `-p, --port` — порт сервера.
* `-s, --stream` — использовать TCP.
* `-d, --dgram` — использовать UDP.
* `--help` — вывод подсказки по использованию.
