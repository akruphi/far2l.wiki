Far2l is Linux fork of FAR Manager v2 developed by elfmz: https://github.com/elfmz/far2l

# Варианты сборок
У far2l три бекенда отрисовки:
* **GUI** — на базе wxWidgets, работает в графическом режиме, идеальный UX, куча зависимостей;
* **TTYXI** — работает в консоли, зависимости буквально от пары иксовых либ (для поддержки всех-всех сочетаний клавиш и буфера обмена), почти идеальный UX;
* **TTY** — чистая консоль, никаких иксовых зависимостей, UX с некоторыми ограничениями.

Подробности: в справке far2l см. раздел _Режимы интерфейса_ / _UI backends_.

В [дебиан](https://packages.debian.org/unstable/utils/far2l) пошёл второй вариант, в [portable](https://github.com/unxed/far2l-deb/tree/master/portable) тоже он.

При сборке вручную `-DUSEWX=no` отключает сборку GUI бекенда. Если wxWidgets не установлены, тоже будет собираться без него. Будет ли собираться модуль ttyxi, зависит от наличия в системе пакетов libx11-dev и libxi-dev. TTY версия собирается всегда. Подробности: https://github.com/elfmz/far2l#additional-build-configuration-options

При установке из PPA пакеты называются так:
* **far2l-gui** — отдельно бекенд GUI;
* **far2l-ttyx** — отдельно бекенд TTYXI;
* **far2l** — базовая версия, только TTY бекенд.

_Особенность сборок под MacOS (спасибо за уточнение t.me/vitalyster): wxWidgets на маке рисуется нативно без иксов и зависимостей от иксов там нет вообще, тогда как ttyxi — наиболее "жирный" вариант, потому что требует иксы._

# Источники far2l
* Основной проект от elfmz: https://github.com/elfmz/far2l
    + PPA: https://launchpad.net/~far2l-team/+archive/ubuntu/ppa
    + Portable сборка: https://github.com/unxed/far2l-deb/tree/master/portable
        - по умолчанию хранит настройки где и обычная в `~/.config/far2l`, но можно при запуске в командной строке задать, например,
`./far2l_portable.run -- -u $(pwd)/far2l_profile` будет сохранять все настройки в папку far2l_profile внутри текущей
    + Custom `.deb's`: https://github.com/unxed/far2l-deb/
    + Debian unstable/sid: 
        - https://packages.debian.org/unstable/utils/far2l
        - http://ftp.debian.org/debian/pool/main/f/far2l/
    + Appimage: https://apprepo.de/appimage/far2l
    + MacOS https://github.com/elfmz/far2l#osxmacos-install :
        - `brew install --cask far2l`
        - готовые (но часто устаревшие) dmg: https://github.com/elfmz/far2l/releases
    + Сборки и инструкции по сборке для разных ОС и дистров: https://github.com/elfmz/far2l/issues/647

* Форк с поддержкой Lua-плагинов: https://github.com/shmuz/far2l
    + Плагины и макросы для Lua-форка: https://github.com/shmuz/LuaFAR-2L
    + PPA: https://launchpad.net/~far2l-team/+archive/ubuntu/lua
    + Скрипты для portable сборки: https://github.com/sorcodiv/far2lua-build
        - Обсуждение portable far2l+lua: https://github.com/shmuz/far2l/discussions/22

# Windows ssh-клиенты, поддерживающие расширенные сочетания клавиш far2l
* Fork of Putty with added far2l TTY extensions support: https://github.com/unxed/putty4far2l
* Kitty (another fork of Putty) also have far2l TTY extensions support: https://github.com/cyd01/KiTTY

# Полезности
* Серия (еже/полу)годовых обзоров достижений far2l от [unxed](https://github.com/unxed):
    - https://habr.com/ru/post/724118/
    - https://habr.com/ru/post/698450/

* Многие комбинации клавиш **Alt-F1**, **Alt-F2**, **Alt-F7** и т.п. перехватываются оболочками GNOME, KDE, Xfce, MacOS и т.п. Для работы отключайте их в настройках оболочек.
    - При переключении языка по **Alt-Shift** может не работать выделение в редакторе вертикальными блоками из-за перехвата оболочкой.
    - **Alt-F1** в GNOME открывает "Applications" menu и не выключается через стандартные настройки; для освобождения данной комбинации использовать `dconf-editor` и в нём в `/org/gnome/shell/extensions/apps-menu/apps-menu-toggle-menu` снять переключатель `Use default value []`.
    - На внешних клавиатурах Mac меняет местами **Alt** и **Win** (считая что ближняя к пробелу клавиша слева — это **Command**, как на клавиатуре макбука).
    - В Xfce очень нетривиально привязки кнопок отключаются, в гуевом туле натыкиваешь, а все равно не работает, лечится конфигом; выдержка из https://russiandesman.dreamwidth.org/2742.html про кейбайндинги:
```
~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml
Удалить или закомментировать строки вида:
    <property name="&lt;Primary&gt;F6" ...      <property name="&lt;Control&gt;F6" ...
После этого вернутся Ctrl+F7 и прочие мелкие радости.
Если строки не удалить, а только снять с них галки в xfce4-keyboard-settings - счастья не будет.
```

* **Ctrl-Alt-F** — в истории (команд, папок, просмотра/редактирования файлов), пользовательском меню, меню выбора точек монтирования и т.п. — переключение в режим _быстрой фильтрации_, т.е. показывать только пункты, содержащие вводимый текст.
    - для автоматического включения фильтрации в истории команд, папок, просмотра/редактирования файлов можно использовать следующие макросы (спасибо за совет [ivanshatsky](https://github.com/ivanshatsky)):
```
[KeyMacros/Shell/AltF8]
Sequence=AltF8 CtrlAltF

[KeyMacros/Shell/AltF11]
Sequence=AltF11 CtrlAltF

[KeyMacros/Shell/AltF12]
Sequence=AltF12 CtrlAltF
```

* Запуск в консоли и **открытие** на панели **текущей директории**:
    - (спасибо за совет [ivanshatsky](https://github.com/ivanshatsky)): в `~/.config/far2l/settings/panel.ini` в секции `[Panel/Left]` или `[Panel/Right]` прописать `Folder=$PWD` (!) внимание: любое сохранение настроек перезапишет этот пункт и надо будет прописывать заново.
    - (спасибо за совет [unxed](https://github.com/unxed)): `far2l --tty -cd .` (можно сделать короткий alias)

* **Использование в качестве unix-редактора "по умолчанию"** (спасибо за совет [ivanshatsky](https://github.com/ivanshatsky)):
    - far2l можно прописать в переменной оболочки `EDITOR`, после чего far2l будет использоваться вместо стандартного `vi` при вызове всяких команд типа `crontab -e` или `vipw` (а также для редактирования описания при вызове `git commit` :)
    - для большинства программ достаточно указать `EDITOR="far2l -e"`
    - нюанс: `mc` не использует при вызове редактора ключ `-e` и в итоге просто запускает фар (возможно есть и другие такие исключения), поэтому на far2l можно сделать симлинк с именем `far2ledit`, и прописывать в переменной его, так он будет работать редактором без дополнительных ключей (при установке far2l из пакетов симлинк `far2ledit` автоматически не создаётся - _проверить_).

* **Выбор кодовых страниц по F8 в редакторе и просмоторщике**. Переключаемые по F8 OEM и ANSI кодовые страницы определяются на основе файла `~/.config/far2l/cp` или, при его отсутствии, переменной среды `LC_CTYPE` (см. `DeduceCodepages()` в `/far2l/WinPort/src/APIStringCodepages.cpp`).
    - Способ 1: согласно https://github.com/shmuz/far2l/issues/16#issuecomment-1351763055 
        > Создайте файл `~/.config/far2l/cp`, в нём поместите 2 строчки:
        > `866`
        > `1251`
        > Перезапустите Фар.
    - Способ 2: переопределить до запуска far переменную среды `LANG`
        - для запуска через ярлык — в файле `/usr/share/applications/far2l.desktop` отредактируйте строку `Exec=far2l` например для русских ANSI=1251 и OEM=866 на `Exec=env LANG=ru_RU.UTF8 far2l`

* **Полезности редактора**
    - **Shift-F2** — пересохранение текущего документа с возможностью изменения _кодовой страницы_, _BOM_, _перевода строк_ (CR LF, CR, LF);
    - **F5** — вкл/выкл отображения пробельных символов (пробелы, табуляции);
    - **Ctrl-F5** — смена для вновь вводимых **TAB** режима ввода: либо остаются **TAB**, либо меняются на заданное число пробелов (настраиваются через **Shift-F5** или **F9**/**Alt-Shift-F9** или на основе файлов `.editorconfig` см. https://editorconfig.org/ и https://github.com/elfmz/far2l/issues/1222 )
    - **Работа с парными скобками в редакторе** поддерживается на уровне плагина **FarColorer** и обладает вкусными возможностями доступными изначально лишь через F11->FarColorer. Для навешивания на эти возможности комбинаций клавиш (как прописано в справке, но не работает) добавить в `~/.config/far2l/settings/key_macros.ini` следующий код (спасибо за совет t.me/yfinkel):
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
* **Полезности просмотрощика**
    - **F5** — просмотр в raw/processed mode: показ дополнительный свойств файла для pdf, картинок, doc и т.п.; для картинок также при наличии внешних программ (`chafa` и т.п.) полноцветный показ самой картинки (к сожалению, при масштабировании в размер окна часто подхватывается из файла низкокачественный preview, а не качественная картинка).

* **Клипборд на свежем windows terminal** (в 11 винде стоит из коробки, в 10 надо ставить) при включённой в настройках far2l опции `OSC 52` по идее работать должен (опция OSC 52 видна в `Menu->Options->Interface settings`, только когда все остальные варианты поддержки клипборда недоступны; так что если не видна, надо запустить far2l так: `far2l --tty --nodetect`)

* **Разные макросы и кастомизации** (спасибо [bigvax](https://github.com/bigvax)):
    - https://github.com/elfmz/far2l/discussions/1146
    - https://github.com/elfmz/far2l/discussions/1300
    - костыль по вызову внешних программ сравнения выбранных на панелях файлов: https://github.com/elfmz/far2l/issues/1042#issuecomment-983533025
