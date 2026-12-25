# Steer — форк

Это форк [splify2/steer](https://github.com/splify2/steer). Оригинал — [splify2/steer](https://github.com/splify2/steer), веб-панель — [freefelt/luci-app-steer](https://github.com/freefelt/luci-app-steer) (форк [splify2/luci-app-steer](https://github.com/splify2/luci-app-steer)).

## Чем отличается

- AmneziaWG работает только через ядро Linux и модуль `kmod-amneziawg`. Userspace/TUN-путь, helper `awg-userspace`, поле `userspace` и варианты сборки full/base для TUN удалены.
- Плагин `awg` и его запись в `CORE_EXT` удалены. Зависимость AmneziaWG проверяет панель (установка `kmod-amneziawg` кнопкой).
- Plain WireGuard и запасной путь через `kmod-wireguard` удалены: AWG-выход всегда использует модуль `amneziawg`.
- **DNS Guard — новая функция форка.** Позволяет оставить AdGuard Home (или другой DNS) основным DNS-сервером и не даёт клиентам обходить его через произвольные DNS: такие запросы можно перенаправлять на основной DNS, блокировать или пропускать. Есть общий белый список DNS-серверов, отдельные разрешённые DNS для конкретных клиентов, исключения для локальных и внутренних DNS и блокировка шифрованного DNS (DoT). Настраивается в панели, раздел DNS.
- Панель использует эти пакеты через `dist/`.

## Сборка

Пакеты собираются штатным `./build.sh` (нужен Docker). Готовые пакеты для проверки лежат в `dist/`; для роутера x86_64 использовать `steer-core-*.apk`/`.ipk`.

Установка ядра вручную:

```sh
# OpenWrt 25.12
apk add --allow-untrusted /tmp/steer-core-*-x86_64.apk
# OpenWrt 24.10/23.05
opkg install /tmp/steer-core-*-x86_64.ipk
```

## Оригинальная документация

- [splify2/steer](https://github.com/splify2/steer)
- [splify2/steer/docs](https://github.com/splify2/steer/tree/main/docs)
- [splify2/luci-app-steer](https://github.com/splify2/luci-app-steer)
