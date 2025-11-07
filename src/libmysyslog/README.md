# libmysyslog

Небольшая библиотека для логирования сообщений в системный журнал **syslog** (динамическая/статическая библиотека).

---

## Возможности

* Инициализация/закрытие сессии syslog
* Запись сообщений разных уровней (info, warning, error и т.д.)
* Удобный C-интерфейс (`libmysyslog.h`)

---

## Требования

* Linux (Debian/Ubuntu/Kali и совместимые)
* Компилятор GCC, `make`, пакеты `build-essential`

---

## Как установить и собрать

### Вариант 1: из исходников в этом репозитории

```bash
# обновить индексы
sudo apt update

# установить инструменты
sudo apt install -y build-essential

# сборка библиотеки (из корня репозитория)
make -C src/libmysyslog            # соберётся libmysyslog.a / libmysyslog.so (зависит от Makefile)
```

### Вариант 2: собрать и установить .deb пакет

```bash
# из корня репозитория, если есть цель deb
make -C src/libmysyslog deb

# пакет появится в каталоге deb/ или в корне проекта (зависит от Makefile)
sudo dpkg -i deb/libmysyslog_1.0-1_amd64.deb
```

> Если сборка .deb не предусмотрена Makefile’ом, см. раздел **Использование** — можно линковаться напрямую на собранные `.a/.so`.

---

## Использование в вашем проекте

Подключите заголовок:

```c
#include "libmysyslog.h"
```

Соберите программу, слинковавшись с библиотекой (пути поправьте под свою структуру):

```bash
# пример статической/динамической линковки
gcc -Iinclude -Lsrc/libmysyslog -o app main.c -lmysyslog
# или, если библиотека установлена системой:
gcc -o app main.c -lmysyslog
```

Мини-пример:

```c
#include "libmysyslog.h"

int main(void) {
    mysyslog_open("myapp");          // инициализация (пример API)
    mysyslog_info("hello from app"); // запись в syslog
    mysyslog_error("oops: %s", "err");
    mysyslog_close();
    return 0;
}
```

---

## Структура (пример)

```
include/
  libmysyslog/
    libmysyslog.h     # публичный заголовок

src/
  libmysyslog/
    libmysyslog.c     # реализация
    Makefile          # сборка .a/.so, цель deb (опционально)

deb/                  # сюда кладётся .deb (если так настроен Makefile)
```

---

## Удаление установленного .deb-пакета

```bash
sudo dpkg -r libmysyslog
```

---

## Примечания

* Если линковщик не находит библиотеку, укажите пути:

  ```bash
  gcc -I/path/to/include -L/path/to/lib -o app main.c -lmysyslog
  export LD_LIBRARY_PATH=/path/to/lib:$LD_LIBRARY_PATH  # для .so во время запуска
  ```
* Для статической сборки используйте `libmysyslog.a`, для динамической — `libmysyslog.so`.

---
