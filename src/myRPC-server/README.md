# myRPC Server

Простой RPC-сервер для удалённого выполнения команд в Unix-системах с проверкой пользователя.

---

## Возможности

* Работа в двух режимах сокетов: **STREAM (TCP)** и **DGRAM (UDP)**
* Аутентификация по списку разрешённых пользователей (`/etc/myRPC/users.conf`)
* Логирование событий через библиотеку **libmysyslog**
* Безопасный запуск команд: вывод `stdout`/`stderr` изолируется во временных файлах `/tmp/myRPC_XXXXXX.{stdout,stderr}`

---

## Требования

* Linux/Unix
* Компилятор C (gcc/clang), `make`
* Установленная/собранная библиотека **libmysyslog**

---

## Установка

1. Скопируйте исполняемый файл сервера в систему (или соберите у себя и скопируйте):

   ```bash
   sudo cp myRPC-server /usr/bin/myRPC-server
   ```
2. Подготовьте каталог конфигурации:

   ```bash
   sudo mkdir -p /etc/myRPC
   ```
3. Создайте/отредактируйте файлы конфигурации (см. примеры ниже).
4. Соберите сервер (если собираете из исходников):

   ```bash
   gcc -o myRPC-server server.c -I/path/to/headers -L/path/to/libs -lmysyslog
   ```

---

## Конфигурация

**Пример `/etc/myRPC/myRPC.conf`:**

```ini
port = 8080
socket_type = stream   # stream | dgram
```

**Пример `/etc/myRPC/users.conf`:**

```text
# Разрешённые пользователи
root
admin
user1
```

---

## Запуск

Ручной запуск:

```bash
sudo /usr/bin/myRPC-server
```

Через systemd (если есть unit-файл):

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myrpc-server
systemctl status myrpc-server
```

---

## Пример использования с клиентом

Запрос от клиента (TCP + JSON):

```bash
./myRPC-client --command "uname -a" --host 127.0.0.1 --port 8080 --stream --json
```

Ожидаемый ответ:

```json
{"code":0,"result":"Linux ..."}
```

Если пользователь не в списке — будет `{"code":1,"result":"user not allowed"}`.

---

## Журналирование и ошибки

Сервер пишет события через **libmysyslog** (инициализация, ошибки сокетов, парсинг, запуск команд).
Проверяйте системный журнал:

```bash
journalctl -u myrpc-server -f
```

---

## Удаление

Если устанавливали вручную:

```bash
sudo rm -f /usr/bin/myRPC-server
sudo rm -rf /etc/myRPC
```

Если ставили как `.deb`:

```bash
sudo dpkg -r myrpc-server
```

---
