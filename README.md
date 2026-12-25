# Steer — форк

Это форк [splify2/steer](https://github.com/splify2/steer). Оригинал — [splify2/steer](https://github.com/splify2/steer), веб-панель — [freefelt/luci-app-steer](https://github.com/freefelt/luci-app-steer) (форк [splify2/luci-app-steer](https://github.com/splify2/luci-app-steer)).

## Чем отличается

- AmneziaWG работает только через ядро Linux и модуль `kmod-amneziawg`. Userspace/TUN-путь, helper `awg-userspace`, поле `userspace` и варианты сборки full/base для TUN удалены.
- Плагин `awg` и его запись в `CORE_EXT` удалены. Зависимость AmneziaWG проверяет панель (установка `kmod-amneziawg` кнопкой).
- Plain WireGuard и запасной путь через `kmod-wireguard` удалены: AWG-выход всегда использует модуль `amneziawg`.
- DNS Guard встроен в ядро: главный DNS, режимы block/redirect/allow для остальных DNS, белый список, индивидуальные DNS у клиента, only_external и блокировка DoT. Настраивается в панели в разделе DNS.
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
