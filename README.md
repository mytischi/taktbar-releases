# Taktbar

Учёт времени по проектам: кнопки проектов в трее, деление времени между параллельными
проектами, вычет простоя, режим «Без сна» для созвонов и рендеров и проценты за неделю
для таблицы трудозатрат.

Здесь публикуются установщики и обновления. Исходный код пока закрыт.

| Система | Файл |
| --- | --- |
| Windows 10/11 | [Taktbar-Windows-setup.exe](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Windows-setup.exe) |
| macOS 11+ (Apple Silicon и Intel) | [Taktbar-macOS.dmg](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-macOS.dmg) |
| Fedora, openSUSE | [Taktbar-Linux.rpm](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux.rpm) |
| Ubuntu, Debian, Mint | [Taktbar-Linux.deb](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux.deb) |
| Omarchy, Arch и любой другой Linux | [Taktbar-Linux.AppImage](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux.AppImage) |

## Windows

1. Скачайте и запустите установщик. Права администратора не нужны, программа ставится для текущего пользователя.
2. Если Windows покажет «Windows защитила ваш компьютер», нажмите «Подробнее» → «Выполнить в любом случае».
   Установщик пока не подписан сертификатом издателя, поэтому SmartScreen его не узнаёт.
3. Значок Taktbar появится под стрелкой ^ справа на панели задач. Перетащите его на панель, чтобы видеть, что идёт запись.

## macOS

1. Откройте `Taktbar-macOS.dmg` и перетащите Taktbar в «Программы».
2. Первый запуск: macOS напишет, что не может проверить разработчика (у Taktbar пока нет
   сертификата Apple). Закройте окно, откройте Системные настройки → Конфиденциальность и
   безопасность, внизу нажмите «Всё равно открыть». Или одной командой в Терминале:
   `xattr -dr com.apple.quarantine /Applications/Taktbar.app`
3. Taktbar живёт в строке меню вверху справа, в Dock его нет.

## Fedora

```sh
sudo dnf install ./Taktbar-Linux.rpm
```

В GNOME (обычная Fedora Workstation) значков в трее нет без расширения. Поставьте его один раз
и перезайдите в систему:

```sh
sudo dnf install gnome-shell-extension-appindicator
gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com
```

Без расширения Taktbar тоже работает: откройте его из списка приложений, и появится окно.

## Omarchy (Hyprland) и Arch

```sh
mkdir -p ~/Applications
mv ~/Downloads/Taktbar-Linux.AppImage ~/Applications/
chmod +x ~/Applications/Taktbar-Linux.AppImage
~/Applications/Taktbar-Linux.AppImage
```

При первом запуске Taktbar добавит себя в меню приложений (Super+Space) и в автозапуск.
Значок появится в трее Waybar. Если AppImage не запускается с ошибкой про FUSE: `sudo pacman -S fuse2`.

## Ubuntu, Debian

```sh
sudo apt install ./Taktbar-Linux.deb
```

## Обновления

Taktbar сам проверяет обновления при запуске и раз в 6 часов. Когда выйдет новая версия,
на значке настроек появится зелёная точка: Настройки → Обновления → «Обновить и перезапустить».
Записанное время сохраняется. На Linux для .rpm и .deb система спросит пароль: пакет ставится
от имени администратора. AppImage обновляется без пароля.

Все версии и список изменений: [Releases](https://github.com/mytischi/taktbar-releases/releases).
