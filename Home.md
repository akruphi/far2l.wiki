Far2l is Linux fork of FAR Manager v2 developed by elfmz: https://github.com/elfmz/far2l

# Версии сборки
У far2l три бекенда отрисовки:
* **GUI** — на базе wxWidgets, работает в графическом режиме, идеальный UX, куча зависимостей
* **TTYXI** — работает в консоли, зависимости буквально от пары иксовых либ (для поддержки всех-всех сочетаний клавиш и буфера обмена), почти идеальный UX
* **TTY** — чистая консоль, никаких иксовых зависимостей, UX с некоторыми ограничениями

В дебиан пошёл второй вариант, в portable тоже он.

При сборке вручную `-DUSEWX=no` отключает сборку GUI бекенда. Если wxWidgets не установлены, тоже будет собираться без него. Будет ли собираться модуль ttyxi, зависит от наличия в системе пакетов libx11-dev и libxi-dev. TTY версия собирается всегда.

При установке из [ppa](https://launchpad.net/~far2l-team/+archive/ubuntu/ppa) пакеты называются так:
* **far2l-gui** — отдельно бекенд GUI
* **far2l-ttyx** — отдельно бекенд TTYXI
* **far2l** — базовая версия, только TTY бекенд

# Источники far2l
* Основной проект от elfmz: https://github.com/elfmz/far2l
    + Debian unstable/sid: 
        - https://packages.debian.org/unstable/utils/far2l
        - http://ftp.debian.org/debian/pool/main/f/far2l/
    + Portable сборка: https://github.com/unxed/far2l-deb/tree/master/portable
        - по умолчанию хранит настройки где и обычная в `~/.config/far2l`, но можно при запуске в командной строке задать, например,
`./far2l_portable.run -- -u $(pwd)/far2l_profile` будет сохранять все настройки в папку far2l_profile внутри текущей
    + Appimage: https://apprepo.de/appimage/far2l
    + Сборки и инструкции по сборке для разных ОС и дистров: https://github.com/elfmz/far2l/issues/647

* Порт с Lua: https://github.com/shmuz/LuaFAR-2L

# Полезности
* Серия еже(полу)годовых обзоров достижений far2l от [unxed](https://github.com/unxed):
    - https://habr.com/ru/post/724118/
    - https://habr.com/ru/post/698450/
* Многие комбинации клавиш **Alt-F1**, **Alt-F2**, **Alt-F7** и т.п. перехватываются оболочками GNOME, KDE и т.п. Для работы отклюйте их в настройках оболочек.
* **Ctrl-Alt-F** - в истории (команд, папок, просмотра), пользовательском меню, меню выбора точек монтирования и т.п. - переключение в режим _быстрой фильтрации_, т.е. показывать только пункты, содержащие вводимый текст.
* Запуск в консоли и **открытие** на панели **текущей директории** (спасибо за совет t.me/IvanShatsky): в `~/.config/far2l/settings/panel.ini` в секции `[Panel/Left]` или `[Panel/Right]` прописать `Folder=$PWD` (!) внимание: любое сохранение настроек перезапишет этот пункт и надо будет прописывать заново.
* **Клипборд на свежем windows terminal** (в 11 винде стоит из коробки, в 10 надо ставить) при включённой в настройках far2l опции `OSC 52` по идее работать должен (опция OSC 52 видна в `Menu->Options->Interface settings`, только когда все остальные варианты поддержки клипборда недоступны; так что если не видна, надо запустить far2l так: `far2l --tty --nodetect`
* **Работа с парными скобками в редакторе** поддерживается на уровне плагина **FarColorer** и обладает вкусными возможностями доступными изначально лишь через F11->FarColorer. Для навешивания на эти возможности комбинаций клавиш (как прописано в справке, но не работает) добавить в `~/.config/far2l/settings/key_macros.ini` следующий код (спасибо за совет t.me/yfinkel):
```
[KeyMacros/Editor/Alt[]
DisableOutput=0x1
Sequence=F11 F 2

[KeyMacros/Editor/Alt]]
DisableOutput=0x1
Sequence=F11 F 3

[KeyMacros/Editor/AltP]
DisableOutput=0x1
Sequence=F11 F 4

[KeyMacros/Editor/Alt;]
DisableOutput=0x1
Sequence=F11 F 5

[KeyMacros/Editor/Alt']
DisableOutput=0x1
Sequence=F11 F 6

[KeyMacros/Editor/AltK]
DisableOutput=0x1
Sequence=F11 F 7

[KeyMacros/Editor/AltO]
DisableOutput=0x1
Sequence=F11 F 8
```