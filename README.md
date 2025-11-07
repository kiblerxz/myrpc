# Описание

**myRPC** — механизм удалённого выполнения команд, состоящий из клиентского и серверного приложений.
Содержит два компонента:

* **myRPC-client** — консольная утилита, отправляющая команды на сервер;
* **myRPC-server** — сервер, принимающий запросы, проверяющий пользователя и исполняющий команду.

---

## Требуемые компоненты

* компилятор **GCC**;
* установленный **make**;
* поддержка сборки deb-пакетов (**dpkg-deb**).

---

## Сборка

Сборка клиента **myRPC-client** и сервера **myRPC-server** через корневой `Makefile`:

```bash
make all
```

Сборка **deb-пакетов** (параллельно будут собраны клиент и сервер):

```bash
make deb
```

Очистка артефактов:

```bash
make clean
```

---

## Установка и базовая настройка

После сборки и создания пакетов можно установить их через `dpkg`:

```bash
sudo dpkg -i deb/myrpc-client_1.0-1_amd64.deb
sudo dpkg -i deb/myrpc-server_1.0-1_amd64.deb
sudo dpkg -i deb/libmysyslog_1.0-1_amd64.deb   # если библиотека вынесена отдельным пакетом
```

---

## Конфигурация сервера

1. Создайте файл `/etc/myRPC/myRPC.conf` с настройками сервера:

```bash
sudo mkdir -p /etc/myRPC
echo -e "port=25565\nsocket_type=stream" | sudo tee /etc/myRPC/myRPC.conf
# варианты: socket_type = stream (TCP) | dgram (UDP)
```

2. Создайте белый список пользователей `/etc/myRPC/users.conf`:

```bash
echo "username" | sudo tee /etc/myRPC/users.conf
```

---

## myRPC-client

Клиент отправляет команду на сервер для выполнения.

### 1. TCP-сокет

```bash
myRPC-client -h 127.0.0.1 -p 25565 -s -c "date"
```

### 2. UDP-сокет

```bash
myRPC-client -h 127.0.0.1 -p 25565 -d -c "date"
```

Подсказка по параметрам:

* `-c, --command` — команда Bash для выполнения;
* `-h, --host` — адрес сервера;
* `-p, --port` — порт сервера;
* `-s, --stream` — использовать TCP;
* `-d, --dgram` — использовать UDP;
* `--help` — показать помощь.

---

## myRPC-server

Запуск сервера, который слушает порт и принимает запросы:

```bash
sudo myRPC-server
```

(Если установлен systemd-юнит, можно: `sudo systemctl enable --now myrpc-server`.)

---

## Журналирование и отладка

Проверяйте логи (если используется syslog/libmysyslog):

```bash
tail -f /var/log/myrpc.log
# либо системный журнал
journalctl -u myrpc-server -f
```

Если что-то не работает:

* проверьте, что пользователь есть в `/etc/myRPC/users.conf`;
* убедитесь, что `socket_type` совпадает у клиента и сервера;
* проверьте, что порт открыт и не занят другой программой (`ss -lntp` / `ss -lnup`).
