---
name: android-tv
description: Configure Android TV / Google TV over the LAN with adb (connect, install apps, settings, diagnostics).
version: 1.0.0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [android-tv, google-tv, adb, smart-tv]
    category: devops
---
# Android TV / Google TV через ADB

## Подготовка (делает пользователь на ТВ)
1. Настройки > Система > О устройстве > несколько раз нажать «Сборка» (Build) — включится режим разработчика.
2. Настройки > Система > Для разработчиков > включить «Отладка по USB» и «Отладка по сети» (Wireless/Network debugging).
3. Узнать IP: Настройки > Сеть и интернет > текущая сеть. Лучше закрепить IP за ТВ в роутере.
4. При первом подключении на ТВ появится запрос «Разрешить отладку?» — выбрать «Всегда разрешать».

## Подключение
- `adb connect <IP>:5555` затем `adb devices` (статус должен быть `device`, не `unauthorized`/`offline`).
- Android 11+ с беспроводной отладкой по коду: `adb pair <IP>:<порт_сопряжения>`, затем `adb connect <IP>:<порт>`.
- Нет связи: `ping <IP>`, проверить, что ПК и ТВ в одной подсети, `adb kill-server && adb start-server`.
- Поиск ТВ в сети: `nmap -p 5555 --open <подсеть>/24`.

## Диагностика (только чтение)
- Модель/версия: `adb shell getprop ro.product.model`, `ro.build.version.release`
- Приложения: `adb shell pm list packages -3` (пользовательские)
- Память: `adb shell df /data`, `adb shell dumpsys meminfo | head -20`
- Сеть: `adb shell dumpsys wifi | grep -i "ssid\|rssi"`

## Действия
- Установить APK: `adb install -r file.apk`
- Запустить приложение: `adb shell monkey -p <package> -c android.intent.category.LAUNCHER 1`
- Остановить: `adb shell am force-stop <package>`
- Кнопки пульта: `adb shell input keyevent KEYCODE_HOME|KEYCODE_BACK|KEYCODE_DPAD_CENTER|KEYCODE_POWER`
- Открыть настройки: `adb shell am start -a android.settings.SETTINGS`
- Отключить предустановленное приложение для пользователя (обратимо): `adb shell pm disable-user --user 0 <package>`; вернуть: `adb shell pm enable <package>`
- Очистить кэш/данные: `adb shell pm clear <package>` (данные теряются — спросить согласие)
- Скриншот: `adb exec-out screencap -p > screen.png`

## Осторожно
- Не удалять системные пакеты (`pm uninstall` без `--user 0`), не делать `reset`/`wipe` без явного согласия.
- Перед массовыми изменениями сохранить список: `adb shell pm list packages > packages-before.txt`.
- ADB открыт без пароля — после настройки предложить выключить «Отладку по сети».
