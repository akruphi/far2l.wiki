**far2l** is Linux port of FAR Manager v2 _developed by elfmz_: https://github.com/elfmz/far2l

**far2m** is Linux port of FAR2 with FAR3 macro system and extended plugins' API _developed by shmuz_: https://github.com/shmuz/far2m

<sup>Большинство информации ниже, описывающей far2l, применимо как к far2l, так и к far2m (*far2m отпочковался от far2l в мае 2022 года и после версии 2.5.0 часть появившихся нововведений в far2m не перетащено*).</sup>

Данное wiki наполняется на основе обсуждений/разъяснений в дружном ![image](https://github.com/user-attachments/assets/e07e773b-1843-40b8-8c57-7f03d64aa006) https://t.me/far2l_ru

<a name="Backends"></a>
# Варианты сборок
У far2l следюущие основные бекенды отрисовки:
* **GUI|WX** (на базе wxWidgets) или **GUI|SDL** — работает в графическом режиме, **идеальный UX**, куча зависимостей
  <sub>(экспериментальный бекенд **GUI|SDL** добавлен в сборке [d968f85](https://github.com/elfmz/far2l/commit/d968f859864461d99dc74c1fed89f2aa82248969) от 22.04.2026 и собирается только при явном указании флага компиляции `-DUSESDL=YES`)</sub>;
* **TTY|Xi** — работает в консоли, зависимости буквально от пары иксовых либ (для поддержки всех-всех сочетаний клавиш и буфера обмена), **почти идеальный UX**;
    + <sub>**TTY|X** — через X11 поддержка буфера обмена, клавиатура через возможности терминала</sub>
    + <sub>(для TTY|Xi получение расширенных данных клавиатуры не работает под Wayland из-за модели безопасности Wayland, при его запуске far2l, начиная с версии 2.6.1, переключается на TTY|X без i; см. подробности [ниже](#wayland))</sub>
* **TTY** — чистая консоль, никаких иксовых зависимостей, **UX с некоторыми ограничениями** (полноценно работает при запуске в [эмуляторах терминалов](#tty-terminals), предоставляющих возможность доступа к буферу обмена и расширенную информацию о клавиатурных событиях).

**(!)** Подробнее про эти и остальные бекенды (**TTY|X**, **TTY|F**, **TTY|w** и т.п.) см. в far2l в встроенной помощи по **F1** в разделе **Режимы интерфейса** / **UI backends**.

<sub>При сборке вручную `-DUSEWX=no` отключает сборку GUI\|WX бекенда. Если wxWidgets не установлены, тоже будет собираться без него. Будет ли собираться модуль TTY|Xi, зависит от наличия в системе пакетов libx11-dev и libxi-dev. TTY версия собирается всегда. Подробности: https://github.com/elfmz/far2l#additional-build-configuration-options </sub>

Версию FAR2L и используемый бекенд можно увидеть в заголовке окна или через псевдо-команду `far:about` <sub>(в far2m через `lm:farabout`)</sub>.

- Если у Вас установлена версия с собранным **GUI** бекендом, то при запуске `far2l` без параметров будет пытаться использоваться он;
- для принудительного запуска терминального варианта **TTY|Xi** используйте в командной строке: `far2l --tty`;
- для принудительного запуска терминального варианта **TTY|X** используйте в командной строке: `far2l --tty --nodetect=xi`;
- для принудительного запуска минимального варианта **TTY** используйте в командной строке: `far2l --tty --nodetect=x`;
- фоновый запуск FAR2L-GUI из командной строки без блокировки терминала: `far2l --notty &`;
- если у Вас FAR2L-GUI скомпилирован и с **SDL** и с **WX**, то принудительный запуск **GUI|SDL**: `far2l --SDL`

(подробнее про ключи запуска см. `far2l --help`).


# Источники far2l
* **far2l** — основной проект от elfmz: https://github.com/elfmz/far2l

    <sub>Перечисленные далее пакеты и сборки бинарников собирают энтузиасты или майнтейнеры официальных репозиториев, беря версию из проекта от elfmz и иногда немного подкручивая настройки и комплектацию.</sub>

    + <a name="PPA"></a>**PPA** (deb-пакеты для **семейства Ubuntu** и совместимых дистрибутивов **Linux Mint**, _обновляется регулярно, обычно в течении суток после обновления у elfmz в ветке master_): https://launchpad.net/~far2l-team/+archive/ubuntu/ppa

        Пакеты называются так:
        * **far2l** — базовая версия, только TTY бекенд;
        * **far2l-gui** — отдельно бекенд GUI|WX (_зависимостями сам притянет базовую far2l_);
        * **far2l-ttyx** — отдельно бекенд TTY|Xi (_зависимостями сам притянет базовую far2l_);
        * **far2l-tiny** — compact version (no GUI, no plugins, no manuals, only English).

        <sub>Для Mint использовать пакет из совместимой версии Ubuntu, например, для Linux Mint Mate 21.2 репозиторий `http://ppa.launchpad.net/far2l-team/ppa/ubuntu jammy main`. Таблицу соответствия версий см., например, в https://en.wikipedia.org/wiki/Linux_Mint#Releases</sub>

        - <details>
            <summary>Переключение между репозиториями PPA и родным Ubuntu <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

            - **Переход на бинарники из PPA**
                ```shell 
                sudo apt remove far2l*                      # нужно, если был установлен far2l
                sudo apt install software-properties-common # нужно, если не установлен add-apt-repository
                sudo add-apt-repository ppa:far2l-team/ppa
                #sudo apt install far2l-gui  # (!) если нужны бекенды чистый+GUI|WX
                #sudo apt install --no-install-recommends far2l-ttyx # (!) если нужны бекенды чистый+TTY|Xi
                #sudo apt install --no-install-recommends far2l      # (!) если нужен только чистый бекенд
                ```

            - Отключение PPA и **возвращение к бинарникам их родного репозитория** [Ubuntu](#ubuntu)
                ```shell 
                sudo apt remove far2l*                      # нужно, если был установлен far2l
                sudo apt install software-properties-common # нужно, если не установлен add-apt-repository
                sudo add-apt-repository --remove ppa:far2l-team/ppa
                #sudo apt install far2l-wx # (!) если нужны бекенды чистый+TTY|Xi+GUI|WX
                #sudo apt install far2l    # (!) если нужны бекенды чистый+TTY|Xi
                #sudo apt install --no-install-recommends far2l # (!) начиная с 2.6.5~ds-3 в 25.10, если нужен только чистый бекенд
                ```

          </details>

    + **Fedora** and **CentOS** packages (_обновляется примерно раз в месяц_): https://copr.fedorainfracloud.org/coprs/polter/far2l

    + <a name="portables"></a>**Portable** (_with TTY X/Xi backend_) | **AppImage** (_with GUI|WX and some extra plugins_): https://github.com/spvkgn/far2l-portable/releases
        - _пересобираются при появлении свежих коммитов у elfmz в ветке master_
        - по умолчанию хранит настройки где и [обычная](#config) в `~/.config/far2l`, но можно при запуске в командной строке задать, например,
`./far2l_<что-то-там>.run -- -u $(pwd)/far2l_profile` будет сохранять все настройки в папку far2l_profile внутри текущей (если не задан параметр `-u`, то используется каталог из переменной окружения `FARSETTINGS` и только при её отсутствии каталог по умолчанию)
        - нюансы сборок **Portable** [см. ниже](#portables_nuance)
        - нюанс сборок **AppImage**: _не работает эскалация привилегий_<sub>, т.к. вызов `sudo` невозможен из-за ограничений FUSE, см. https://github.com/AppImageCrafters/AppRun/issues/64#issuecomment-2091079799 </sub>.
        - **AppImage** и портативный **far2l...-glibc.run** содержат внутри себя и [arclite](./far2l:-Arclite-or-MultiArc) и свежий собранный **7z.so**, остальные портативные не содержат плагина **arclite**.

    + <a name="static"></a>**far2l SDL static-everywhere** (_экспериментальный проект от unxed_): https://github.com/unxed/static-everywhere


    + <a name="debian"></a>**Debian**/**Ubuntu** официальные репозитории

        | сборка<br>far2l | **Debian**<br><sup>(_sid (unstable) / 14 forky (testing) / 13 trixie / 12 bookworm-backports_)</sup> | <a name="ubuntu"></a> **Ubuntu**<br><sup>(на основе пакета из Debian)</sup> |
        | ---: | --- | --- |
        | **GUI\|WX** | `sudo apt install far2l-wx`<br><sup>(начиная с _far2l 2.6.4_)</sup> | `sudo apt install far2l-wx`<br><sup>(начиная с _plucky 25.04_)</sup> |
        | **TTY\|Xi** | `sudo apt install far2l` | `sudo apt install far2l`<br><sup>(начиная с _mantic 23.10_)</sup> |
        | **TTY**<br><sub>(без автоматической<br>установки зависимостей,<br>используемых<br>TTY\|X и Netrocks)</sub> | `sudo apt install --no-install-recommends far2l`<br><sup>(начиная с _far2l 2.6.5~ds-3_)</sup> | `sudo apt install --no-install-recommends far2l`<br><sup>(начиная с _questing 25.10_)</sup> |
        | | <sup> https://packages.debian.org/search?keywords=far2l <br> http://ftp.debian.org/debian/pool/main/f/far2l <br> https://tracker.debian.org/pkg/far2l <br> https://buildd.debian.org/status/package.php?p=far2l </sup> | <sup> https://packages.ubuntu.com/search?keywords=far2l <br> http://ftp.ubuntu.com/ubuntu/pool/universe/f/far2l/ <br> https://launchpad.net/ubuntu/+source/far2l </sup> |

        - <sub>Начиная с **far2l 2.6.4** Debian/Ubuntu пакеты собираются с **python** подплагинами.</sub>
        - <sub>В Debian / Ubuntu версия пакета, попавшая в дистрибутив, **фиксируется** и получает только обновления безопасности/исправления существенных багов. Однако в старых дистрибутивах через **backports** возможно получение версий пакета соответствующих свежему дистрибутиву — подключение **backports**: [Debian Backports](https://backports.debian.org/Instructions/) и [Ubuntu Backports](https://help.ubuntu.com/community/UbuntuBackports).</sub>

    + **Список дистрибутивов куда попал far2l**: https://repology.org/project/far2l/versions

    + Сборки и инструкции по сборке для разных ОС и дистров: https://github.com/elfmz/far2l/issues/647

    + Спеки сборок под разные системы: https://github.com/elfmz/far2l/tree/master/packaging
        - buildroot-скрипты для сборки под embedded платформы, такие как OpenWRT или DDWRT — теперь можно запустить far2l даже на роутере
        - Debian
        - openSUSE
        - OS X / macOS

    + **OpenWrt**: https://github.com/spvkgn/far2l-openwrt

    + **FAR2L Flatpak build** (Nightly): https://github.com/spvkgn/far2l-flatpak
        - (!) доступ к файловой системе ограничен песочницей Flatpak (даже при разрешении доступа **All system files (filesystem=host)** - всё, что недоступно запустившему пользователю не показывает)
        - конфиги лежат в укромном месте flatpak'а: `~/.var/app/io.github.elfmz.far2l/config/far2l/`

    + <a name="viklequick"></a>**OpenSUSE**, **Fedora**, **Ubuntu**, **Debian 12** от viklequick (_обновляется регулярно, обычно в течении суток после обновления у elfmz в ветке master_): https://download.opensuse.org/repositories/home:/viklequick/

      ⚠ Внимание: пакеты от viklequick содержат дополнительный и экспериментальный код, не содержащийся в master от elfmz, см. описание в разделе "Main differences to master" в [readme в его ветке main](https://github.com/viklequick/far2l/tree/main#main-differences-to-master).

      <sub>Нарезка пакетов мелкой лапшой:</sub>
        - <sub>`far2l-core` - только терминал (базовый)</sub>
        - <sub>`far2l-ttyxi` - добавление keys/clipboard через X</sub>
        - <sub>`far2l-wxgtk` - добавление графического фронт-энда</sub>
        - <sub>плагины нетрокса, россыпью: `far2l-plugins-netrocks-ftp`, `far2l-plugins-netrocks-nfs`, `far2l-plugins-netrocks-sftp`, `far2l-plugins-netrocks-shell`, `far2l-plugins-netrocks-smb`, `far2l-plugins-netrocks-webdav`, `far2l-plugins-netrocks-aws-s3`</sub>
        - <sub>`far2l-plugins-arclite`</sub>
        - <sub>`far2l-plugins-imageview`</sub>
        - <sub>`far2l-plugins-python` - пайтон, кому надо, без virtualenv - пользуется системным</sub>
        - <sub>дополнительные плагины не из far2l, написанные отдельно: `far2l-plugins-editwrap`, `far2l-plugins-netcfg`, `far2l-plugins-processes`, `far2l-plugins-sqlite`</sub>
        - <sub>Мета-пакеты для тех, кому удобно поставить одной командой все и сразу:</sub>
            - <sub>`far2l-desktop` - объединяет установку `far2l-core`, `far2l-ttyxi`, `far2l-wxgtk`, `far2l-plugins-netrocks-ftp`, `far2l-plugins-netrocks-nfs`, `far2l-plugins-netrocks-sftp`, `far2l-plugins-netrocks-shell`, `far2l-plugins-netrocks-smb`, `far2l-plugins-netrocks-webdav`, `far2l-plugins-netcfg`, `far2l-plugins-processes`, `far2l-plugins-sqlite`</sub>
            - <sub>`far2l-server` - объединяет установку `far2l-core`, `far2l-ttyxi`, `far2l-plugins-netrocks-ftp`, `far2l-plugins-netrocks-sftp`, `far2l-plugins-netrocks-shell`</sub>

      <sub>Также, можно скомбинировать свою личную сборку из пакетов поменьше.</sub>

      <sub>в sources.list добавлять так: `deb https://downloadcontentcdn.opensuse.org/repositories/home:/viklequick/<ос_версия> ./`</sub>

    + **Termux**: https://github.com/spvkgn/far2l-termux
        - про разные способы запуска far2l под Android см. в ![image](https://github.com/user-attachments/assets/e07e773b-1843-40b8-8c57-7f03d64aa006) https://t.me/far2l_ru/39960 и https://t.me/far2l_ru/39962

    + **macOS** https://github.com/elfmz/far2l#macos-binaries :
        - `brew install --cask far2l` <sub>(см. https://formulae.brew.sh/cask/far2l )</sub>
        - готовые (_редко обновляется_) dmg: https://github.com/elfmz/far2l/releases


* <a name="unxed"></a>Всякие **полезности от unxed**:
    + Подборка полезностей для файлового менеджера far2l: https://github.com/unxed/far2ltricks/
    + Скрипт для собственной сборки `.deb` из исходников: https://github.com/unxed/far2ltricks/blob/main/deb/make_far2l_deb.sh
    + **Staging ветка far2l**, куда принимаются патчи, не принятые пока в основную версию elfmz, для тестирования и быстрой доставки самых важных исправлений нуждающимся пользователям:
        - ветка: https://github.com/unxed/far2l/tree/staging
        - Portable & AppImage на основе staging (_пересобираются при появлении свежих коммитов у unxed в ветке staging_): https://github.com/unxed/far2l/releases
        - PPA на основе staging (_пересобирается раз в сутки при наличии изменений в staging_): https://launchpad.net/~far2l-team/+archive/ubuntu/staging
            - <sub>при использовании совместно с основным [PPA](#PPA) приоритет можно задать для конкретного ppa: https://help.ubuntu.com/community/PinningHowto#Example_.231:_Pinning_the_ubuntu-x-swat.2Fq-lts-backport-precise_PPA </sub>
        - обсуждение в дружном: ![image](https://github.com/user-attachments/assets/e07e773b-1843-40b8-8c57-7f03d64aa006) https://t.me/far2l_ru
        - при желании можно прислать PR в эту ветку обычным способом

* <a name="plugins"></a>**Встроенные плагины** (входят в стандартную сборку _far2l от elfmz_, полный список установленных плагинов см. через псевдо-команду `far:about`):
    + **ADB** (ADB Plugin / Плагин ADB - см. [adb/README.md](https://github.com/elfmz/far2l/blob/master/plugins/adb/README.md)): _плагин панелей_ <sub>(добавлен 22.04.2026)</sub>
    + **align** (Align block / Выровнять блок): _плагин редактора_
    + **arclite** (ArcLite): _плагин панелей_ <sub>(добавлен 22.07.2025 в **экспериментальном режиме** - требует более глубокого тестирования на разных платформах - [подробности и баги](./far2l:-Arclite-or-MultiArc))</sub>
    + **autowrap** (Auto wrap / Автосвёртка): _плагин редактора_
    + **calc** (Calculator / Калькулятор): _плагин панелей, редактора, просмоторщика_
    + **colorer** (FarColorer - раскраска синтаксиса для типов файлов в редактора): _плагин редактора_
    + **compare** (Advanced compare / Расширенное сравнение): _плагин панелей_
    + **drawline** (Draw lines / Рисовать линии): _плагин редактора_
    + **editcase** (Change Case / Регистр): _плагин редактора_
    + **editorcomp** (Editor Autocomplete / Автодополнение редактора): _плагин редактора_
    + **edsort** (Sort rows / Сортировать строки): _плагин редактора_ <sub>(добавлен 12.11.2025)</sub>
    + **filecase** (Case conversion / Преобразование регистра): _плагин панелей_
    + **gitgutter** (GitGutter): _плагин редактора_ <sub>(добавлен 24.05.2026)</sub>
    + **hexitor** (Hex editor / Шестнадцатеричный редактор): _плагин панелей, редактора, просмоторщика_ <sub>(добавлен 21.09.2025)</sub>
    + **ImageViewer** (Image Viewer): _плагин панелей_ <sub>(добавлен 08.11.2025)</sub>
    + **incsrch** (Incremental Search / Быстрый поиск): _плагин редактора_
    + **inside** (Inside - внутрь ELF файлов и документов по Ctrl+PgDown): _плагин панелей_
    + **jumpword** (JumpWord - см. [jumpword/README.md](https://github.com/elfmz/far2l/tree/master/plugins/jumpword/README.md)): _плагин редактора_ <sub>(добавлен 22.08.2026),</sub> <sub>(в описании пример прописывания в `key_macros.ini` быстрого вызова через комбинации клавиш)</sub>
    + **memo** (Memo - см. [memo/README.md](https://github.com/elfmz/far2l/tree/master/plugins/memo/README.md)): _общий плагин панелей, просмоторщика, редактора, диалогов_ <sub>(добавлен 07.03.2026)</sub>
    + **MTP** (MTP Plugin / Плагин MTP - см. [mtp/README.md](https://github.com/elfmz/far2l/blob/master/plugins/mtp/README.md)): _плагин панелей_ <sub>(добавлен 27.06.2026)</sub>
    + **multiarc** (Archive support / Работа с архивами): _плагин панелей_
    + **NetRocks** (NetRocks - SFTP/SCP/SHELL/FTP/FTPS/SMB/NFS/WebDAV/AWS S3 connectivity): _плагин панелей_
    + **OpenWith** (OpenWith): _плагин панелей_ <sub>(добавлен 21.09.2025)</sub>
    + **SimpleIndent** (отступ по Tab/Shift-Tab выделенного блока в редактора): _плагин редактора_
    + **tmppanel** (Temporary panel / Временная панель): _плагин панелей_
    + **transformer** (Transform / Преобразовать): _плагин панелей_ и _редактора_ <sub>(добавлен 01.08.2026)</sub>
    + **truncate** (Truncate File / Обрезать файл - <sub>удаляет концевые пробелы/табуляции в строках и пустые строки в конце файла</sub>): _плагин редактора_ <sub>(добавлен 31.01.2026)</sub>

* <a name="plugins_py"></a>Про **Python plugins**: [python/configs/plugins/read-en.txt](https://github.com/elfmz/far2l/blob/master/plugins/python/configs/plugins/read-en.txt) & [python/configs/plugins/readme-plugins.txt](https://github.com/elfmz/far2l/blob/master/plugins/python/configs/plugins/readme-plugins.txt) & [#694](https://github.com/elfmz/far2l/issues/694) & [#982](https://github.com/elfmz/far2l/issues/982) & [#1261](https://github.com/elfmz/far2l/issues/1261)
    + _Python plugins **входят** в far2l от elfmz_, **по умолчанию отключены**; для использования far2l должен быть собран (в системе должны стоять пакеты `python3-dev`, `python3-cffi`):
        - сборка с опцией `-DPYTHON=yes` (начиная с https://github.com/elfmz/far2l/pull/2420): using system interpreter and packages available in system (`cffi`)
        - <sub>устарелые варианты (до https://github.com/elfmz/far2l/pull/2420 ) (в системе должны стоять пакеты `libpython3-dev`, `libffi-dev`, `python3-venv`)</sub>
            - <sub>с опцией `-DPYTHON=yes` — far2l собирается с python через `virtualenv`</sub>
            - <sub>с опцией `-DVIRTUAL_PYTHON=python3` — в cmake и в пакет уже ничего лишнего не попадает, используется системный python, но в системе тогда нужны установленные python-пакеты `cffi`, `pcpp` (необходимы для сборки) и `debugpy`, `adbutils` (необходимы для работы плагинов написанных на пайтоне); актуальный список нужных пакетов см. в [prebuild.sh](https://github.com/elfmz/far2l/blob/master/plugins/python/src/prebuild.sh)</sub>
        - при некорректных сборках (совет автора из https://github.com/elfmz/far2l/issues/1818#issuecomment-1704766853):
            > Not every time a python plugin is created correctly, cmake/make copies files betwen python source and build/install directory and maybe you have a mismatch between c code and python code. Sometimes it helps me to run these commands:
            ```shell
            #!/bin/bash
            rm build/*
            rm -rf build/python
            rm -rf build/install/Plugins/python
            ```
    + про python-плагин **uadb** для доступа к андроиду из фара: https://github.com/elfmz/far2l/issues/1207#issuecomment-1523735293
    + про python-плагин **udocker** для доступа к docker из фара: https://github.com/elfmz/far2l/issues/1500#issuecomment-1528872903
    + про сборку и создание python-плагинов:
        - https://github.com/elfmz/far2l/issues/2373
        - https://github.com/elfmz/far2l/issues/2382

* <a name="plugins_ext"></a>**Внешние плагины/макросы** (внешние плагины _**не входят** в far2l от elfmz_; могут быть взяты от авторов в виде бинарников и положены в каталог плагинов установленного far2l, обычно `/usr/lib/far2l/Plugins`; или добавлены в локальный каталог исходных кодов far2l, прописаны в CMakeLists.txt и собраны сразу вместе с far2l):
    + **netcfg** (far2l net interfaces configuration plugin): https://github.com/VPROFi/netcfgplugin
    + **sqlplugin** (far2l sql db (sqlite, etc..) plugin): https://github.com/VPROFi/sqlplugin
    + **processplugin** (far2l processes plugin): https://github.com/VPROFi/processes
    + **far2l-fuse** (far2l plugin to ease sshfs/curlftpfs FUSE mounts): https://github.com/unxed/far2l-fuse <sub>(требуется сборка far2l с ключом `-DLEGACY=yes`)</sub>
    + **gvfspanel** (far2l plugin to work with Gnome VFS): https://github.com/cycleg/far-gvfs
    + **xTRD-xSCL-far2l** (far2l version of xTRD and xSCL plugins for ZX Spectrum TR-DOS disk images): https://github.com/atsidaev/xTRD-xSCL-far2l
    + **exif-tools** (set of scripts for EXIF timestamps manipulation): https://github.com/russiandesman/exif-tools (независимый набор скриптов, ставится отдельно + прописывается вызов из far2l через [user_menu.ini](https://github.com/russiandesman/exif-tools/blob/master/FAR_menuconfigs/Linux/user_menu.ini))
    + **far2l-EditWrap** (port of EditWrap plugin for far2l Linux Far Manager fork): https://github.com/unxed/far2l-EditWrap <sub>(по сравнению с встроенным плагином **Align block** ничего существенного не добавляет, интересен как пример портирования плагинов)</sub>
    + **far2l-fpc-helloworld** (пример портирования pascal-плагинов с использованием FreePascal): https://github.com/unxed/far2l-fpc-helloworld

* **Wiki от elfmz**: https://github.com/elfmz/far2l/wiki

* <a name="encyclopedia"></a>**far 2 encyclopedia** (от виндовой версии, но много полезного, например, там про макро язык, разметку языка помощи и т.п.):
    + CHM: https://github.com/elfmz/far2l/issues/1135
    + Оригинальный CHM лежит внутри MSI-пакетов far2.x86.msi/far2.x64.msi, которые можно скачать из https://farmanager.com/history.php (две самые последние ссылки)
    + Online (раздел по макросам _из раннего far3, часть информации не совместима с far2l_): https://api.farmanager.com/ru/macro/
        - области действия макросов: https://api.farmanager.com/ru/macro/about/macroarea.html
    + Online (раздел по языку разметки помощи): https://api.farmanager.com/ru/language/

<sub>_Note: смотреть CHM в Linux, например, через [xCHM](https://github.com/rzvncj/xCHM) (наиболее корректно) или через [Okular](https://ru.wikipedia.org/wiki/Okular) — просмотр CHM как подряд идущих страниц, но возможны сбои рендеринга текста ссылок и области щелчка по ним._</sub>

* Клавиатурные макросы лежат в `~/.config/far2m/settings/key_macros.ini` (более точнее о расположении конфигов см. [ниже](#config))
    + Примеры клавиатурных макросов см. ниже: про [Colorer](#colorer) и [Разные макросы](#key_macros)

* См. также [far2l для тех, кто коммитит](../wiki/far2l-%D0%B4%D0%BB%D1%8F-%D1%82%D0%B5%D1%85,-%D0%BA%D1%82%D0%BE-%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D0%B8%D1%82)

# Источники far2m
* <a name="far2m"></a>**far2m** — форк от shmuz с поддержкой **Lua**-макросов и плагинов (Lua-макросы и Lua-плагины введены и используются в windows far3): https://github.com/shmuz/far2m

    <sup>*Far2m отпочковался от far2l в мае 2022 года и после версии 2.5.0 часть появившихся нововведений в far2m не перетащено (например, даты в истории и т.п.)*</sup>

    + **Макросы и плагины** для Lua-форка: https://github.com/shmuz/luafar2m
    + **PPA** (deb-пакеты для **семейства Ubuntu** и совместимых дистрибутивов **Linux Mint**, _обновляется регулярно, обычно в течении суток после обновления у shmuz в master_): https://launchpad.net/~far2l-team/+archive/ubuntu/lua
        - *в едином deb пакете сразу все бекенды TTY+TTY|Xi+GUI|WX, соответственно зависимости X11, которые при установке на сервера потянут излишние пакеты.*
    + <a name="portables_far2m"></a>**Portable**: 
        - **Portable** (_with TTY X/Xi backend_): https://github.com/spvkgn/far2m-portable/
            - _пересобирается при появлении свежих коммитов у shmuz в ветке master_
            - запуск без параметров — запуск с плагинами и **всеми** lua-макросами, взятыми из https://github.com/shmuz/luafar2m (список всех макросов и клавиши их вызывающие см. через плагин **Macro Browser**)
            - запуск c параметром `./far2m*.run -- --nomacros` — запуск с плагинами, но **без** lua-макросов (вы можете отдельно скачать только нужные вам макросы, размещая их в пользовательском каталоге `~/.config/far2m/Macros/scripts`)
        - <sub>Устарелые варианты Portable (_with GUI|WX backend_)</sub>
            - <sub>https://github.com/sorcodiv/far2lua-build/releases (вариант от sorcodiv)</sub>
            - <sub>https://github.com/Zeroes1/far2m-portable (вариант от Zeroes1)</sub>
            - <sub>оба варианта включают _нечасто обновляемый бинарник amd64_ и скрипты для самостоятельной portable сборки</sub>
        - нюансы сборок Portable [см. ниже](#portables_nuance)
        - обсуждение portable far2m (far2l+lua): https://github.com/shmuz/far2m/discussions/22 и https://github.com/shmuz/far2m/discussions/55#discussioncomment-8764619
    + **Manuals** (в формате CHM): https://github.com/shmuz/far2m/tree/master/luafar/manuals
    + **Wiki от shmuz**: https://github.com/shmuz/far2m/wiki
    + Классический формат макросов far2 (из файла `~/.config/far2m/settings/key_macros.ini`) игнорируется; работают только Lua-макросы как в far3
    + Lua-макросы (подробности в [macroapi_manual_linux.chm](https://github.com/shmuz/far2m/blob/master/luafar/manuals/macroapi_manual_linux.chm))
        - размещать в каталоге `~/.config/far2m/Macros/scripts` или создавая там подкаталоги (с любой глубиной вложенности)
        - имена самих файлов с макросами - на усмотрение пользователя, только расширение должно быть правильное (`.lua` или `.moon`);
        - каждый файл может содержать произвольное количество макросов;
        - пример клавиатурных макросов см. ниже про [Colorer](#colorer);
        - макросы, записанные вручную с клавиатуры:
            - <sup>помещаются far2m в `~/.config/far2m/Macros/internal` и не рекомендуются для ручного редактирования в файлах;</sup>
            - <sup>появятся в `~/.config/far2m/Macros/internal` только после сохранения конфигурации фара (или команды `macro:save`).<sup>
        - внутри far2m/Far3 есть конвертор классических клавиатурных макросов из `key_macros.ini` в Lua - Lua-плагин **macro2lua**: https://github.com/shmuz/luafar2m/tree/main/Plugins/macro2lua/src

# Работа far2l в терминалах и дистанционный доступ к far2l на удаленном компьютере
* <a name="immortal"></a> Сообщения при старте терминальной версии `Some far2l-s lost in space-time nearby:`
    - если работу far2l завершается **не штатно** (по **F10**), а вылетом терминала (в том числе и закрытие терминала пользователем по крестику в заголовке окна), то far2l пытается выжить и создает в `/tmp/far2l_3e8_0/TTY` <sub>(точное имя временного каталога уточняйте по **F9**->Commands->About FAR)</sub> запись о сессии. И при каждом запуске не GUI far2l проверяет там наличие файлов. Если есть, то выводит информацию `Some far2l-s lost in space-time nearby:` и предлагает подключиться к одной из сессий.
<sub>Проблема идет тогда, когда эти сессии фара прибиты были. Файлы в `/tmp/far2l_3e8_0/TTY` не удаляются. И при каждом старте он спрашивает про это.</sub>

    - данная возможность очень полезна при **обрыве сессии** — запущенный на удаленном far2l не умирает, а остается **ждать переподключения** (поведение изменяется ключами запуска `--immortal` и `--mortal`), и при последующем запуске far2l найдёт предыдущий запущенный и попробует **восстановиться** (сообщения `Some far2l-s lost in space-time nearby:`).

        - в случае если переподключение с нового ip, а серверный sshd ещё довольно долго ждёт переподключения с того же ip и far2l не подхватывается, то следующим [скриптом](https://stackoverflow.com/a/66233757/1020550) можно грохнуть все сеансы кроме текущего, после чего старый far2l подхватывается уже нормально:
            ```shell
            #!/bin/bash
            current=$(tty | cut -d/ -f3-)
            all=$(ps -A -o tty | grep pts/ | grep -v $current)
            for i in $all ; do
                pkill -9 -t $i
            done
            ```

* Для передачи на запущенный на удалённом компьютере far2l **расширенных сочетаний клавиш** и **буфера обмена** необходимо инициировать соединение из **умеющих это клиентов** ([см. ниже](#tty-terminals)).

* <a name="termpaste"></a>Особенность **вставки** в **терминалах**:
    - Есть комбинация **вставки терминала** (терминал имитирует ввод с клавиатуры) и есть **вставка самого фара** (сам far2l делает paste). При этом комбинация вставки терминала в разных терминалах разная (и может перекрывать стандартные клавиши вставки far2l **Shift-Ins** или **Ctrl-V**).
    - В версии без [TTY|X](#Backends) или [TTY|F](#ttyf) (или без включенной поддержки [OSC 52](#osc52) как в far2l, так и в терминале) вставка самого фара использует его **внутренний буфер** (т.к. far2l не получает доступ к системному буферу обмена), а вставка терминала — **системный буфер обмена** (см. пояснения в [#3286](https://github.com/elfmz/far2l/issues/3286#issuecomment-4017143063)).
    - Ни гном, ни кде не хотят `OSC 52` целиком поддерживать из соображений безопасности: записать в клипборд — пожалуйста, а вот читать оттуда — ни-ни (см. в [#1110](https://github.com/elfmz/far2l/issues/1110#issuecomment-948434163)).


# <a name="tty-terminals"></a> Терминалы  и ssh-клиенты, поддерживающие расширенные сочетания клавиш far2l для чистой терминальной версии far2l TTY

<sub>Данный раздел про настройку эмуляторов терминалов и ssh-клиентов под именно минимальную **TTY** версию far2l. В остальных эмуляторах терминалов минимальная far2l-TTY работает с разной степенью **ограниченности функционала** (в части распознавания модификаторов и комбинаций клавиш клавиатуры и системный буфер обмена). Однако в остальных эмуляторах терминалов более-менее работает **TTY|X** и **TTY|Xi** версии при доступности/пробросе X11 (см. [Особенность вставки в терминалах](#termpaste) и [Перехват клавиш эмуляторами терминалов](#keysterms)).</sub>

Теперь даже минимальная **TTY** версия far2l умеет **с поддержкой почти всех клавиш** работать в следующих эмуляторах терминалов, используя их расширенные возможности передачи клавиш (по ссылке [история и технические подробности](https://github.com/elfmz/far2l/issues/1575)).

<a name="osc52"></a> Для взаимодействия с **клипбордом** в части из них необходимо не забыть включить `OSC 52` как в **настройках far2l** (опция `OSC 52` видна в `Menu->Options->Interface settings`, только когда все остальные варианты поддержки клипборда недоступны; так что если не видна, надо запустить far2l так: `far2l --tty --nodetect`), так и в **настройках терминалов** необходимо разрешить [OSC 52](https://www.reddit.com/r/vim/comments/k1ydpn/a_guide_on_how_to_copy_text_from_anywhere/) (по умолчанию `OSC 52` отключен в части терминалов из соображений безопасности; `OSC 52` в куче терминалов реализован только для режима copy, а paste из терминала идёт через т.н. [bracketed paste mode](https://en.wikipedia.org/wiki/Bracketed-paste)).

Больше не надо использовать TTY|Xi, для которой для удаленной работы приходилось x-forwarding включать и исковые либы на сервер ставить — теперь из коробки все (по крайней мере, в этих терминалах).

См. также [Сравнение-терминалов](../wiki/%D0%A1%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D1%82%D0%B5%D1%80%D0%BC%D0%B8%D0%BD%D0%B0%D0%BB%D0%BE%D0%B2)

* <a name="ttyf"></a> Встроенный **терминал far2l-gui** (_Linux_, _macOS_, _*BSD_):
    + **TTY|F режим** — клавиши и буфер обмена через _far2l TTY extensions support_
    + запускаем графический `far2l`, внутри него делаем `ssh example.com` (лучше из NetRocks plugin, но можно и просто в командной строке), там запускаем удаленный `far2l` в консольном режиме: `far2l` в командной строке локального far2l на панели активного соединения NetRocks (если far2l на той стороне не в $PATH, то явный путь), ключи никакие не нужны, дальний far2l сам понимает, что здесь его собрат и использует обмен в формате TTY|F.
    + выдержка из помощи far2l по F1 раздел _Режимы интерфейса_ / _UI backends_:
        > Если вы хотите запустить far2l удаленно с максимальным удобством, то рекомендуется либо запустить
его из сессии подключения NetRocks, что позволяет использовать TTY|F режим. Если же это невозможно -
рекомендуется запускать far2l в SSH сессии с включенным доверенным форвардингом протокола X11 и
сжатием (ssh -Y -C ...) что позволяет использовать режим TTY|Xi или хотя бы TTY|X. При этом крайне не
рекомендуется использовать доверенный форвардинг X11 при подключении к не доверенному серверу,
поскольку это открывает коду, исполняемому на удаленном сервере, неконтролируемую возможность
прослушивания ваших клавиатурных нажатий, копирования содержимого буфера обмена и скриншотов окон.
Таким образом, TTY|F режим является единственным безопасным методом удаленного запуска far2l на не
доверенном сервере с поддержкой всех привычных клавиатурных сочетаний и прочих удобств.
    + выдержка из помощи far2l по F1 _NetRocks plugin_ раздел _Command line and remote FAR2L_:
        > When entering commands in command line when panel displays usual files list you can open connection
by typing NetRocks-supported protocol URL, like sftp://192.168.1.15 or alternatively you can open
preconfigured site by invoking its name between triangle brackets and prefixed with net: prefix,
like: net:<SITE>
When entering commands in command line when panel displays active NetRocks connection of SFTP and SCP
protocols - NetRocks will execute them directly on remote host, opening full-featured pseudoterminal
for controlling remotely-executed commands. This essentially allows using NetRocks as SSH client with
FAR2L-extended pseudoterminal.
If you're working in GUI-based FAR2L you can run remote TTY-mode FAR2L directly in NetRocks SFTP/SCP
connected panel and work in that remote FAR2L with user experience of local GUI-based version (full
keyboard support, clipboard sharing, desktop notifications) as well as being sure that if connection
suddenly drops - remote work will not be killed instantly, since remote terminal-based FAR2L will
remain alive and active in background and next time you will reconnect and re-launch far2l - it will
prompt to activate that backgrounded FAR2L instance.

* <a name="kovidgoyal-kitty"></a> **kovidgoyal's kitty** (_Linux_, _macOS_, _*BSD_): https://github.com/kovidgoyal/kitty & https://sw.kovidgoyal.net/kitty/ (_поддерживается, начиная с версии far2l от 08.04.2023, commit [e1f2ee0](https://github.com/elfmz/far2l/commit/e1f2ee0ef2b8332e5fa3ad7f2e4afefe7c96fc3b)_)
    + **TTY|k режим** — расширенное взаимодействие клавиш осуществляется с помощью https://sw.kovidgoyal.net/kitty/keyboard-protocol
    + для взаимодействия с клипбордом необходимо включить режим [OSC 52](#osc52)
    + <a name="kovidgoyal-kitty-keys"></a> чтобы https://github.com/kovidgoyal/kitty/ не перехватывал **Shift-Ins** <sub>(вставка средствами kitty из другого системного клипборда, чем по умолчанию использует far2l)</sub> и **Ctrl-Shift-стрелки**, в `~/.config/kitty/kitty.conf` (согласно [kitty-faq](https://sw.kovidgoyal.net/kitty/faq/#i-cannot-use-the-key-combination-x-in-program-y)) допишите
        ```
        map shift+insert no_op
        map ctrl+shift+right no_op
        map ctrl+shift+left no_op
        map ctrl+shift+home no_op
        map ctrl+shift+end no_op
        enable_audio_bell no
        ```
        <sup>(здесь также отключаем `enable_audio_bell`, чтоб при просмотре двоичных файлов не возникали раздражающие бипы)</sup>


    + настройка kitty под far2l и far2l под kitty однострочником:
        ```shell
        (pkill -f far2l || true) & sed -i 's/OSC52ClipSet=0/OSC52ClipSet=1/g' ~/.config/far2l/settings/config.ini; [ -f ~/.config/kitty/kitty.far2l.bak ] && exit; mv ~/.config/kitty/kitty.conf ~/.config/kitty/kitty.far2l.bak; echo -e "map shift+insert no_op\nmap ctrl+shift+right no_op\nmap ctrl+shift+left no_op\nmap ctrl+shift+home no_op\nmap ctrl+shift+end no_op\nenable_audio_bell no" > ~/.config/kitty/kitty.conf
        ```
    + BUG в старых версиях kitty "Copy selection to clipboard appends, does not replace": https://github.com/elfmz/far2l/issues/2038

* <a name="alacritty"></a> **Alacritty** (_Linux/FreeBSD_, _macOS_, _Windows_): https://github.com/alacritty/alacritty & https://alacritty.org/
    + **TTY|k режим** — расширенное взаимодействие клавиш осуществляется с помощью режима kitty
    + для взаимодействия с клипбордом необходимо включить режим [OSC 52](#osc52), включен по умолчанию, нужно включать только внутри far2l
    + в _Windows_ должен быть установлен `conpty.dll` (см. https://github.com/alacritty/alacritty/issues/8360 )

* <a name="rio"></a> **Rio Terminal** (_Linux/FreeBSD_, _macOS_, _Windows_): https://github.com/raphamorim/rio & https://raphamorim.io/rio/
    + **TTY|k режим** — расширенное взаимодействие клавиш осуществляется с помощью режима kitty
    + для взаимодействия с клипбордом необходимо включить режим [OSC 52](#osc52), включен по умолчанию, нужно включать только внутри far2l

* <a name="ghostty"></a> **Ghostty** (_Linux_, _macOS_): https://github.com/ghostty-org/ghostty & https://ghostty.org/
    + **TTY|k режим** — расширенное взаимодействие клавиш осуществляется с помощью режима kitty
    + для взаимодействия с клипбордом необходимо включить режим [OSC 52](#osc52), включен по умолчанию, нужно включать только внутри far2l

* <a name="foot"></a> **foot** (_Linux Wayland_): https://codeberg.org/dnkl/foot
    + **TTY|k режим** — расширенное взаимодействие клавиш осуществляется с помощью режима kitty
    + для взаимодействия с клипбордом необходимо включить режим [OSC 52](#osc52), включен по умолчанию, нужно включать только внутри far2l

* <a name="wezterm"></a> **Wez's Terminal Emulator** (_Linux_, _FreeBSD_, _Windows_): https://github.com/wez/wezterm & https://wezfurlong.org/wezterm (_поддерживается, начиная с версии far2l от 10.04.2023, commit [97aecaa](https://github.com/elfmz/far2l/commit/97aecaaa00915c704ed27586e2aa8266b52dcfaa)_)
    + расширенное взаимодействие клавиш осуществляется
        - в _Linux/FreeBSD_ через **TTY|k режим** — режим [kitty](https://wezfurlong.org/wezterm/config/key-encoding.html#kitty-keyboard-protocol), который в wezterm надо включать вручную: прописать в `~/.wezterm.lua` строку `config.enable_kitty_keyboard = true`
        - в _Windows_ через **TTY|w режим** — [win32-input-mode](https://wezfurlong.org/wezterm/config/key-encoding.html#windows), который включен по умолчанию (в Windows режим kitty похоже сломан и его включать ни в коем случае не нужно)
        - в _macOS_ в wezterm проблема с модификаторами https://github.com/elfmz/far2l/issues/2112 и похоже режим kitty не работает корректно (_!!! уточнить что работает, а что нет у wezterm в macOS !!!_)
    + для взаимодействия с клипбордом необходимо включить режим [OSC 52](#osc52)
    + <a name="wezterm-keys"></a> чтобы https://github.com/wez/wezterm не перехватывал **Ctrl/Shift-PgUp/PgDn** и **Ctrl-Shift-стрелки**, в `~/.wezterm.lua` (согласно [faq](https://wezfurlong.org/wezterm/config/keys.html)) допишите
        ```
        config.keys = {
          {key = 'PageUp',     mods = 'CTRL',  action = wezterm.action.DisableDefaultAssignment,},
          {key = 'PageDown',   mods = 'CTRL',  action = wezterm.action.DisableDefaultAssignment,},
          {key = 'PageUp',     mods = 'SHIFT', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'PageDown',   mods = 'SHIFT', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'LeftArrow',  mods = 'SHIFT|CTRL', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'RightArrow', mods = 'SHIFT|CTRL', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'UpArrow',    mods = 'SHIFT|CTRL', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'DownArrow',  mods = 'SHIFT|CTRL', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'Home',       mods = 'SHIFT|CTRL', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'End',        mods = 'SHIFT|CTRL', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'PageUp',     mods = 'SHIFT|CTRL', action = wezterm.action.DisableDefaultAssignment,},
          {key = 'PageDown',   mods = 'SHIFT|CTRL', action = wezterm.action.DisableDefaultAssignment,},
        }
        ```

* <a name="iTerm2"></a> **iTerm2** (_macOS_): https://gitlab.com/gnachman/iterm2/ & https://iterm2.com/ (_поддерживается, начиная с версии far2l от 21.04.2023, commit [65b964c](https://github.com/elfmz/far2l/commit/65b964c97a2f278394a04fffdd06d7d1d35beedc)_)
    + **TTY|a режим** — расширенное взаимодействие клавиш осуществляется с помощью [iTerm2 "raw keyboard" protocol](https://gitlab.com/gnachman/iterm2/-/issues/7440#note_129307021)
    + для взаимодействия с клипбордом необходимо включить режим `OSC 52` как в [far2l](#osc52), так и в самом iTerm2: откройте `настройки` / `preferences` и перейдите в `Общие настройки` / `General`; включите опцию `Приложения в терминале могут получить доступ к буферу обмена` / `Applications in terminal may access clipboard`
    + _особенности реализации поддержки iTerm2 в far2l_:
        - правый **Option** (версия **Alt** на маках) трактуется  как правый **Control**, т.к. правый **Control** есть не на всех мак-клавиатурах (**Command** использовать нельзя — он занят хоткеями самого терминала, а правый **Alt** в far2l всё равно не используется);
        - после Paste режим расширенной поддержки клавиатуры включается не сразу, а после **первого нажатия** любой кнопки из тех, что работают в **классическом терминальном режиме**.

* <a name="xterm"></a> **xterm** (_Linux/FreeBSD_): https://invisible-island.net/xterm/
    + **TTY режим** — передачу буфера обмена через `OSC 52` не поддерживает; часть из расширенных сочетаний клавиш доступны, если запускать
        ```
        term -fa 'Monospace' -fs 12 -xrm '*modifyOtherKeys:2' -xrm '*formatOtherKeys:1' -e "printf '\033[?1036h' && far2l --tty --nodetect=xi" &
        ```
        где `modifyOtherKeys:1` — работает меньше сочетаний клавиш; `modifyOtherKeys:2` — Alt+буквы работают только на латинице ([баг](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1093056) в xterm).

* <a name="putty_forks"></a> (!) _Оригинальный Putty не корректно пересылает в far2l некоторые клавиатурные комбинации_. Под Windows используйте специальные форки putty с поддержкой _far2l TTY extensions support_:

    * **Putty-Zeroes-Mod** (Windows ssh-клиент на базе _0.84 putty_): https://github.com/Zeroes1/Putty-Zeroes-Mod
        + **TTY|F режим** — клавиши и буфер обмена через _far2l TTY extensions support_
        + <details>
           <summary>Особенности проекта <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

            + <sub>OSC52 support with dynamic buffer</sub>
            + <sub>Auto-login password [saved without encode]</sub>
            + <sub>Smooth scroll</sub>
            + <sub>Fix Modern Standby</sub>
            + <sub>Change font size with CTRL[Shift]+MOUSEWHEEL</sub>
            + <sub>Portable Mode [Options: -export-to-ini \ -export-to-reg]</sub>
            + <sub>автор обещает обновлять по мере обновления putty</sub>

        </details>

    * **putty4far2l** (Windows ssh-клиент на базе _старой версии 0.78 putty_): https://github.com/unxed/putty4far2l & https://github.com/ivanshatsky/putty4far2l/releases
        + **TTY|F режим** — клавиши и буфер обмена через _far2l TTY extensions support_

    * <a name="cyd01_KiTTY"></a> **cyd01's KiTTY** (Windows ssh-клиент): https://github.com/cyd01/KiTTY & https://www.9bis.net/kitty
        + **TTY|F режим** — клавиши и буфер обмена через _far2l TTY extensions support_
        + выключение перехвата клавиш **Ctrl-F3**...**Ctrl-F7** самим KiTTY: в файле `%APPDATA%\Roaming\KiTTY\kitty.ini` заменить `shortcuts=yes` на `shortcuts=no`; если нужно отключить только какие-то специфические шорткаты, их можно переназначить на другие сочетания в секции `[Shortcuts]` того же файла (например **F7** обычно перехватывается принтером `print=` и `printall={CONTROL}p`)
        + цветовая схема сессии (править после сохранения сессии в реестре или в файле `Sessions\имя_сессии`) для проброса полных цветов far2l:
            ```
            Colour0\187,187,187\
            Colour1\255,255,255\
            Colour2\0,0,0\
            Colour3\85,85,85\
            Colour4\0,0,0\
            Colour5\0,255,0\
            Colour6\0,0,0\
            Colour7\85,85,85\
            Colour8\128,0,0\
            Colour9\255,85,85\
            Colour10\0,187,0\
            Colour11\85,255,85\
            Colour12\187,187,0\
            Colour13\255,255,85\
            Colour14\0,0,128\
            Colour15\85,85,255\
            Colour16\187,0,187\
            Colour17\255,85,255\
            Colour18\0,128,128\
            Colour19\85,255,255\
            Colour20\187,187,187\
            Colour21\255,255,255\
            ```

    * **putty-nd** (Windows ssh-клиент): https://sourceforge.net/projects/putty-nd/ & https://github.com/noodle1983/putty-nd
        + **TTY|F режим** — клавиши и буфер обмена через _far2l TTY extensions support_
        + для поддержки far2l включите опции `Global Settings` ⇒ `Global Far2l Support` (подробнее: https://sourceforge.net/p/putty-nd/feature-requests/36/)

    * **putty 0.82+**: начиная с версии 0.82 в ванильном putty в настройках клвиатуры можно выставить `Xterm 216+` и `xterm-style bitmap` (подробнее: https://github.com/elfmz/far2l/issues/2630), но оригинальный PuTTY не может передавать буфер обмена.

* <a name="conhost"></a> в _Windows 11_ предпочтительно использование консольных терминалов, настроенных на работу через **классический Windows Console Host (conhost)** или через [ConEmu](https://conemu.github.io), и затем по `ssh` уже заходить на удаленный хост, где используется far2l
    + например `conhost cmd`, затем вручную `ssh`
    + или сразу `conhost ssh <ваше подключение>`
    + или `conhost far` - запустит windows far2 или windows far3 (см. https://forum.farmanager.com/viewtopic.php?p=172575#p172575 ) и из под него уже `ssh`

* свежий **Windows Terminal** (в win11 стоит из коробки, в win10 надо ставить) (_поддерживается, начиная с версии far2l от конца марта 2023 года_)
    + **TTY|w режим** — расширенное взаимодействие клавиш осуществляется с помощью [win32-input-mode](https://github.com/microsoft/terminal/pull/6309)
    + для взаимодействия с клипбордом необходимо включить режим [OSC 52](#osc52)
    + (!) в Windows Terminal присутствуют **баг с мышью** ([15083](https://github.com/microsoft/terminal/issues/15083)) и **баг сброса палитры при переключении раскладки клавиатуры** ([11522](https://github.com/microsoft/terminal/issues/11522) и [19460](https://github.com/microsoft/terminal/issues/19460)), которые возможно когда-нибудь поправят в microsoft
    + рекомендуется отключить перехват самим windows-terminal ряда традиционных для Far клавиш: https://github.com/FarGroup/FarManager/issues/845#issuecomment-2195521262

* <a name="windows_ssh"></a><a name="windows_ssh_CtrlC"></a> **Рекомендуемые связки для Windows → Linux → far2l** (несовместимость дистанционного доступа из-под Windows через ряд клиентов **ssh.exe**, в частности ssh от git, и комбинации **Ctrl+C**)

    - Используйте [putty4far](#putty_forks) или другие перечисленные выше терминалы/ssh-клиенты, работающие через [TTY\|F](#ttyf)
        - плюсы: под [putty4far](#putty_forks) клавиши и буфер обмена работают сразу через через [TTY\|F](#ttyf) - ничего отдельно включать/настраивать не надо (**LCtrl**, **RCtrl** различаются, **Ctrl-C** корректно работает);
        - минусы:
            - <sub>в putty4far могут досаждать сложности в настройке подключения - настройки делаются в GUI, хранятся отдельно от `~/.ssh/config`;</sub>
            - <sub>в putty4far самые новые алгоритмы шифрования могут не поддерживаться;</sub>
            - <sub>putty4far запускается в отдельном окне, а не в табе общесистемного терминала windows.</sub>

    - Рекомендация от [michaellukashov](https://github.com/michaellukashov):

        удобная и беспроблемная связка: **Windows Terminal** + **PowerShell** + `C:\Windows\System32\OpenSSH\ssh.exe` (или `C:\Programs\OpenSSH-Win64\ssh.exe`) + **far2l**

        В этой конфигурации:

        - **Ctrl+C** работает корректно — и в самом far2l, и в запущенных под far2l консольных приложениях (`omp`, `htop`, и т.п.);

        - расширенные сочетания клавиш передаются через **TTY\|w режим** ([win32-input-mode](https://github.com/microsoft/terminal/pull/6309));

        - буфер обмена — через [OSC 52](#osc52).

        (!) **Избегайте** `C:\Programs\Git\usr\bin\ssh.exe` для подключения к far2l — этот MSYS2-based порт некорректно обрабатывает `CTRL_C_EVENT` под ConPTY и **рвёт сессию** по **Ctrl+C**.


    - <details>
       <summary>Подробное описание проблемы части windows клиентов ssh.exe и комбинации Ctrl+C <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

        - Под Windows Terminal (а также WezTerm / Alacritty / прочее) есть проблема, выглядящая так

            1. Запускаем WT
            2. Запускаем в нем ssh.exe
            3. Запускаем удаленный far2l
            4. Иногда (!) **Ctrl+C** приводит к разрыву сессии ssh

            Связана она с тем, что ssh.exe это консольный (в терминах микрософта — Conhost) порт OpenSSH, и запуск выглядит так
            ```txt
            WindowsTerminal.exe
              └── ConPTY                        ← здесь генерируется CTRL_C_EVENT (двойная доставка)
                    └── conhost.exe             ← владелец process group
                          └── ssh.exe
                                ├── MSYS2-сборка (Git\usr\bin, Cygwin):
                                │     трансляция сигнала ломается → разрыв сессии
                                └── Win32-сборка (OpenSSH-Win64, System32\OpenSSH):
                                      корректно отличает input byte от CTRL_C_EVENT → работает
            ```

            При нажатии **Ctrl+C** под ConPTY возникает **двойная доставка**:

            - **input byte** `0x03` — пишется в stdin ssh.exe → пересылается на удалённую сторону как данные;
            - **console control event** `CTRL_C_EVENT` — генерируется через `GenerateConsoleCtrlEvent` против process group, в которой работает ssh.exe.

            Дальнейшее поведение зависит от того, **какой именно** `ssh.exe` обрабатывает этот event:

            - `C:\Programs\Git\usr\bin\ssh.exe` (MSYS2-based) **рвёт сессию**
            - `C:\Windows\System32\OpenSSH\ssh.exe` (нативный Win32 от Microsoft) **работает корректно** внутри дочернего процесса
            - `C:\Programs\OpenSSH-Win64\ssh.exe` (нативный Win32 от Microsoft) **работает корректно** внутри дочернего процесса
            - WSL `ssh` (Linux OpenSSH внутри WSL) работает: вообще не задействует ConPTY

        - **Решение 1:** использовать нативный Win32 `ssh.exe` (рекомендуется)
            - Самое простое решение — убедиться, что вызывается именно нативный порт Microsoft, а не MSYS2-сборка. См. [как проверить, какой ssh.exe вызывается](#ssh-which).

        - **Решение 2:** альтернативные ssh-клиенты, не использующие ConPTY
            - **putty4far2l** (см. [выше](#putty_forks)) — с поддержкой [**TTY\|F режима**](#ttyf) (far2l TTY extensions), рекомендуется при работе с far2l;
            - **KiTTY** (GUI mode) — также поддерживает TTY\|F;
            - **встроенный SSH в WezTerm** (`wezterm ssh user@host`) — поддерживает TTY\|k (режим kitty);
            - **mintty** (из Cygwin/MSYS2) — `mintty ssh user@host`. mintty вообще не использует ConPTY и потому не страдает проблемой Ctrl+C. *Оговорка:* mintty не поддерживает win32-input-mode, поэтому расширенные сочетания клавиш far2l в нём работают с ограничениями (аналогично чистому TTY-режиму);
            - **WSL** (`wsl ssh user@host`) — OpenSSH из Linux-подсистемы, полностью обходит ConPTY.

        - <a name="ssh-ctrlc-git"></a> Почему `Git\usr\bin\ssh.exe` рвёт сессию по **Ctrl+C**
            - `ssh.exe` из Git for Windows — это MSYS2-based сборка. MSYS2 предоставляет слой POSIX-совместимости (cygwin1.dll), который перехватывает Win32 console control events (`CTRL_C_EVENT` через `GenerateConsoleCtrlEvent`) и пытается транслировать их в POSIX-сигналы (`SIGINT`). При работе под ConPTY (Windows Terminal) эта трансляция срабатывает **некорректно**: MSYS2-слой интерпретирует `CTRL_C_EVENT` как сигнал для *самого ssh-клиента*, и ssh разрывает соединение.
            - Нативный `OpenSSH-Win64\ssh.exe` от Microsoft не использует MSYS2-слой и корректно отличает «Ctrl+C как input byte `0x03` для удалённой стороны» от «Ctrl+C как `CTRL_C_EVENT` для локального процесса».

         - <a name="ssh-which"></a> Как узнать, какой `ssh.exe` вызывается
            - Пользователи часто не знают, какой именно `ssh.exe` вызывается — `PATH` может подставить Git'овский вместо системного.
            - В PowerShell:

                ```powershell
                Get-Command ssh | Select-Object Source
                ```

            - Если путь содержит Git\usr\bin — это проблемная MSYS2-сборка;
            - Если путь — C:\Windows\System32\OpenSSH\ssh.exe или C:\Programs\OpenSSH-Win64\ssh.exe — это нативный Win32-порт от Microsoft, работает корректно.

            - Для принудительного использования нативного порта — алиас в $PROFILE:

                ```powershell
                Set-Alias ssh "C:\Windows\System32\OpenSSH\ssh.exe"
                ```
                или
                ```powershell
                Set-Alias ssh "C:\Programs\OpenSSH-Win64\ssh.exe"
                ```
    </details>

# Известные проблемы и решения (перехват комбинаций клавиш оболочками, особенности far2l в терминалах и под Wayland, проблемы буфера обмена)

## Перехват комбинаций клавиш оболочками

* Оригинальный Putty некорректно пересылает в far2l некоторые клавиатурные комбинации. Под Windows используйте [специальные форки putty с поддержкой far2l TTY extensions support](#putty_forks).

* <a name="keys_sticky"></a> **Липкие управляющие кнопки**: если ваше окружение не дает вам использовать некоторые кнопкосочетания из-за ограничений TTY режима или если кнопкосочетание занято внешней программой то вы можете использовать липкие управляющие кнопки. Это означает
кнопка, которая виртуально остается нажатой до нажатия следующей не-управляющей (цифро-символьной) кнопки:
    - **Ctrl+SPACE** дает липкий CONTROL
    - **Alt+SPACE** дает липкий ALT
    - **правый_Ctrl+SPACE** дает липкий правый CONTROL
    - **правый_Alt+SPACE** дает липкий правый ALT 

    Другим способом получить работоспособные горячие кнопки может быть перенастройка [общесистемные хоткеев](#keysshells), внешних программ (с целью освободить нужные сочетания) или же использование опции [эксклюзивной обработки нажатий](#keysshells_exclusive) (только в GUI режиме под X11). См. также [клавиатурные макросы для урезанных клавиатур](#key_macros).


* <a name="keysshells"></a>Многие комбинации клавиш **Alt-F1**, **Alt-F2**, **Alt-F7**, **Ctrl-стрелки** и т.п. используются как **общесистемные хоткеи** и глобально **перехватываются оболочками** _GNOME_, _KDE_, _Xfce_, _macOS_ и т.п. Для работы отключайте их в настройках оболочек (desktop environment = DE).
    - Отключение возможно визуально в настройках оболочек (например в _GNOME 42_: Settings ⇒ Keyboard ⇒ Keyboard Shortcuts ⇒ View and Customize Shortcuts) - нудно по всем пройтись и отключить лишние.
        - Под _GNOME_ и построенных на его основе (_Unity_, _Mate_, _Cinnamon_, ...) можно использовать `dconf-editor org.gnome.desktop.wm.keybindings` для просмотра и изменения глобальных сочетаний клавиш.
        - **Alt-F1** в _GNOME_ открывает "Applications" menu и не настраивается через стандартные настройки; для освобождения данной комбинации использовать `dconf-editor` и в нём в `/org/gnome/shell/extensions/apps-menu/apps-menu-toggle-menu` снять переключатель `Use default value []`.
    - При переключении языка по **Ctrl-Shift** из-за перехвата оболочкой могут не работать все комбинации с ней (**Ctrl-Shift-стрелки** — пометка в редакторе по словам, **Ctrl-Shift-PgDn** — переход на symlink и т.п.).
    - подборка скриптов для **отключения глобальных клавиш** через `gsettings` и конфигурационные файлы: https://github.com/unxed/far2ltricks/tree/main/unbindkeys и https://github.com/elfmz/far2l/issues/2326
        - <details>
            <summary>в частности, отключение глобальных клавиш в GNOME или Cinnamon через gsettings <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

            + _GNOME Terminal_
                ```shell
                # turn off F10 usage in GNOME Terminal
                gsettings set org.gnome.Terminal.Legacy.Settings menu-accelerator-enabled false
                ```

            + _GNOME_ DE
                ```shell
                # turn off some gnome wm-specific hot keys
                gsettings set org.gnome.desktop.wm.keybindings panel-main-menu "[]" 		# Alt+F1
                gsettings set org.gnome.desktop.wm.keybindings panel-run-dialog "[]" 		# Alt+F2
                #gsettings set org.gnome.desktop.wm.keybindings close "[]" 			# Alt+F4
                gsettings set org.gnome.desktop.wm.keybindings unmaximize "['']" 		# Alt+F5
                gsettings set org.gnome.desktop.wm.keybindings begin-move "['disabled']" 	# Alt+F7
                gsettings set org.gnome.desktop.wm.keybindings begin-resize "['disabled']" 	# Alt+F8
                gsettings set org.gnome.desktop.wm.keybindings toggle-maximized "['']" 		# Alt+F10
                ```

            + _Cinnamon_
                ```shell
                # for cinnamon:
                gsettings set org.cinnamon.desktop.keybindings.wm panel-main-menu "[]" 		# Alt+F1
                gsettings set org.cinnamon.desktop.keybindings.wm panel-run-dialog "[]" 	# Alt+F2
                #gsettings set org.cinnamon.desktop.keybindings.wm close "[]" 			# Alt+F4
                gsettings set org.cinnamon.desktop.keybindings.wm unmaximize "['']" 		# Alt+F5
                gsettings set org.cinnamon.desktop.keybindings.wm begin-move "['']" 		# Alt+F7
                gsettings set org.cinnamon.desktop.keybindings.wm begin-resize "['']" 		# Alt+F8
                gsettings set org.cinnamon.desktop.keybindings.wm toggle-maximized "['']" 	# Alt+F10
                ```
            </details>

    - В _KDE Plasma_ можно включить игнорирование глобальных хоткеев для конкретного окна / приложения:
        - делается это либо через
`Параметры системы` ⇒ `Приложения и окна` ⇒ `Диспетчер окон` ⇒ `Особые параметры окон` ⇒ `Создать`,
        - либо через меню окна far2l:
`Дополнительно` ⇒ `Настроить индивидуальные параметры приложения`, кнопка `Добавить свойство`,
и там, в подразделе `Внешний вид и обход проблем`, пункт `Игнорировать глобальные комбинации клавиш`.

    - В _Xfce_ очень нетривиально привязки кнопок отключаются, в гуевом туле натыкиваешь, а все равно не работает, лечится конфигом; выдержка из https://russiandesman.dreamwidth.org/2742.html (см. также https://github.com/russiandesman/far2l-friendly-xfce-keybindings ) про кейбайндинги:
        ```
        ~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml
        Удалить или закомментировать строки вида:
            <property name="&lt;Primary&gt;F6" ...      <property name="&lt;Control&gt;F6" ...
        После этого вернутся Ctrl+F7 и прочие мелкие радости.
        Если строки не удалить, а только снять с них галки в xfce4-keyboard-settings - счастья не будет.
        ```
    - Комбинация записи макроса **Ctrl-.** с 2021 перехватывается оболочкой ([подробности и вариант отключения](https://askubuntu.com/questions/1372781/new-ctrl-period-key-sequence-default-in-21-10)), но т.к. на русской раскладке точка на другой клавише, то на русской запуск записи макроса отрабатывает (начало записи макроса по **Ctrl-.**; то, что запись макроса идёт, видно по букве **R** в верхнем левом углу; окончание записи макроса по **Ctrl-.** и затем ввод комбинации клавиш, навешиваемой на запуск макроса).

* <a name="keysshells_exclusive"></a>В **far2l-GUI** (только под X11, _к сожалению, под Wyalnd / xwayland не работает_) есть возможность **эксклюзивного захвата модификаторов** (F9⇒Options⇒Input settings⇒Exclusively handle hotkeys that include / F9⇒Параметры⇒Параметры ввода⇒Эксклюзивная обработка нажатий, включающих), что позволит не переназначать комбинации в оболочке, но, например, при захвате **Alt** также обломится и глобальный **Alt-Tab**. Обсуждение: https://github.com/elfmz/far2l/issues/2007
    - <sub>в KDE Plasma 6.1 включение эксклюзивного захвата из внутри far2l не работает; помогает только установка свойств приложения через меню окна: `Дополнительно` ⇒ `Настроить индивидуальные параметры приложения`, кнопка `Добавить свойство`, и там, в подразделе `Внешний вид и обход проблем`, пункт `Игнорировать глобальные комбинации клавиш`.</sub>

* <a name="keysterms"></a>**Эмуляторы терминалов** также часто не передают запущенным в них консольным приложениям часть комбинаций клавиш, или не различают нажатие различных комбинаций модификаторов (Ctrl, Alt и т.п.).
    - стандартный **gnome-terminal** в Ubuntu перехватывает **F10** (настраивается 
![](https://user-images.githubusercontent.com/92621645/230721117-66db280a-46f7-454d-a4f7-dcf9e0c659b6.png)
 ⇒ Preferences ⇒ General: Uncheck "`Enable the accelerator key (F10 by default)`"), остальные комбинации клавиш настраиваются ![](https://user-images.githubusercontent.com/92621645/230721117-66db280a-46f7-454d-a4f7-dcf9e0c659b6.png) ⇒ Preferences ⇒ Shortcuts
    - про **kovidgoyal's kitty** [см. выше](#kovidgoyal-kitty-keys)
    - про **wezterm** [см. выше](#wezterm-keys)
    - в **qterminal** возможно потребуется сменить **режим эмуляции** на **linux**, т.к. при default замечена бага — Backspace внутри far2l попадают как Ctrl+Backspace

## Особенности под Wayland

* <a name="wayland"></a>**Особенности** под **Wayland** или под **WSL+WSLg** (при проблемах с буфером обмена и/или комбинациями клавиш в FAR2L-GUI/TTY|X)
    - Версии far2l с **2.6.1** (и сборки 2.6.0 чуть ранее, начиная с конца марта 2024):
        - автоматически определяют запуск под Wayland и отключают несовместимые опции — внутри терминалов для TTY|Xi получение клавиатурных событий не работает под Wayland из-за модели безопасности Wayland, при его запуске far2l переключается на TTY|X без i;
        - для GUI исправлен баг с некорректной работой с буфером обмена под Wayland;
        - для TTY|X под сторонними эмуляторами терминала проблема остаётся — лучше взять эмулятор терминала с OSC 52 и запускать внутри него `far2l --tty --nodetect=x`, что позволит включить OSC 52 внутри far2l (см. выше про [OSC 52](#osc52)).

    - <details>
        <summary>Информация в раскрываемом блоке актуальна только для более старых сборок far2l (до версии far2l 2.6.1)  <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

        - <sub>FAR2L (режимы GUI и TTY|X) для получения расширенных сочетаний клавиш использует возможности X11, которые из соображений безопасности ограничены в чистом Wayland'е при запуске из под терминалов.</sub>
        - <sub>Для адекватной работы FAR2L **GUI** в **Wayland** (и в **Win11 wslg**) помогает запустить в режиме [xWayland](https://wiki.archlinux.org/title/Wayland_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)#XWayland), указав переменную среды `GDK_BACKEND=x11`:</sub>
            + <sub>запуск из консоли: `GDK_BACKEND=x11 far2l`;</sub>
            + <sub>внутри ярлыка `/usr/share/applications/far2l.desktop` заменить `Exec=far2l` на `Exec=env GDK_BACKEND=x11 far2l`</sub>
        - <sub>При запуске в эмуляторе терминала режим xWayland не даёт процессам не владеющим окном полноценного доступа к клавиатурным событиям и тут совет запускать бекенд **TTY** или только **TTY|X**:</sub>
            + <sub>принудительное неиспользование расширенных клавиатурных возможностей X11 при запуске в консоли: `far2l --tty --nodetect=xi --ee`</sub>
        - <sub>Глобальные советы для **GNOME** (**Ubuntu 22.04...24.04...**, свежие **Fedora 25...** и новее и т.п.):</sub>
            + <sub>**Загрузка только X11**  = **запрет загрузки Wayland**:</sub>
                + <sub>в файле `/etc/gdm3/custom.conf` **под sudo** в разделе `[daemon]` раскомментировать строку `WaylandEnable=false` (см. https://docs.fedoraproject.org/en-US/quick-docs/configuring-xorg-as-default-gnome-session/ ) и перелогинится/перезагрузится</sub>
                + <sub>команда для автоматического изменения этой строки: `sudo sed -i 's/#WaylandEnable=false/WaylandEnable=false/' /etc/gdm3/custom.conf`</sub>
            + <sub>**смена по умолчанию на X11** сессии при графическом логине:</sub>
                + <sub>в файле `/etc/gdm3/custom.conf` **под sudo** в разделе `[daemon]` добавить строку `DefaultSession=gnome-xorg.desktop` (см. https://askubuntu.com/a/1464319/894968 ) и перелогинится/перезагрузится</sub>
                + <sub>команда для автоматического добавления этой строки: `sudo sed -i '/^\[daemon\]/a DefaultSession=gnome-xorg.desktop' /etc/gdm3/custom.conf`</sub>

        - <sub>подробности: https://github.com/elfmz/far2l/issues/2053, https://github.com/elfmz/far2l/issues/2041, https://github.com/shmuz/far2m/issues/17#issuecomment-1344709147 и https://github.com/elfmz/far2l/issues/1658 </sub>

        </details>

    - <sub>про причины таких ограничений Wayland: ![image](https://github.com/user-attachments/assets/e07e773b-1843-40b8-8c57-7f03d64aa006) https://t.me/far2l_ru/13852, https://t.me/far2l_ru/13853 и далее.</sub>

## Проблемы буфера обмена

* <a name="clipboard_wsl"></a>Проблема с **буфером обмена под WSL**:
    - после отключения замусоривание **$PATH** в `/etc/wsl.conf` через
        ```
        [interop]
        appendWindowsPath=false
        ```
        буфер обмена в far2l и far2m перестает работать (и копирование в буфер, и вставка из буфера)
    - решение — добавить в `/home/user/.profile`:
        ```
        export PATH="$PATH:/mnt/c/Windows/system32"
        ```
    - Источник: https://github.com/elfmz/far2l/issues/1658#issuecomment-3279302313

* <a name="clipboard_workaround"></a>Костыль решения **проблем с буфером обмена** (использования внешних консольных утилит для работы с буфером обмена) — решение, если встроенные средства почему-то не получают доступ к буферу обмена (замечено в не X11-средах: wayland и wslg):
    - `~/.config/far2l/clipboard` — bash-скрипт (должен иметь права выполнения chmod +x) для работы с буфером обмена, если встроенные средства почему-то не получают доступ (также можно указывать разово на произвольный файл скрипта через аргумент командной строки `--clipboard`)
    - Подробнее: https://github.com/elfmz/far2l/issues/1658#issuecomment-1546638648 и [commit от 13.05.23](https://github.com/elfmz/far2l/commit/f87b91e3d8326ce4970de9b8238c69c6d8d2850b)
    - Варианты скриптов для не X11 сред: https://github.com/elfmz/far2l/issues/1520

## Командная строка far2l и bash

* <a name="shell"></a>Внутренняя командная строка far2l полноценно работает только через **bash**:
    - Можно сменить оболочку через **F9⇒Параметры⇒Настройки командной строки⇒Использовать шелл**, но тогда командная строка будет работать с значительными ограничениями/ошибками, особенно с собственными командами оболочки, см. https://github.com/elfmz/far2l/issues/1264#issuecomment-1045334082
    - Если в вашей системе нет **bash**, желательно установить его и использовать только bash в far2l.
    - Если по умолчанию ваша системная оболочка не bash, возможно, вам будет удобно также прописать ваши переменные среды, алиасы и т.п. в файлах запуска bash.
    - far2l в процессе работы выставляет переменную окружения `$HISTCONTROL=ignorespace` для исключения из истории bash рабочих обращений (far2l всегда начинает команды с пробела); если вы поменяли шелл на другой, который не понимает `$HISTCONTROL`, то в историю оболочки будут сыпаться рабочие команды
        - для **zsh** помогает добавить в **.zshrc** на выбор или глобально `setopt HIST_IGNORE_SPACE` (эквивалентно `setopt -g`) или только под far2l `[ -n "$FARPID" ] && setopt HIST_IGNORE_SPACE` или `[ -n "$FARPID" ] && unset HISTFILE`
        - опыт прописывания на macOS переменных в bash: https://github.com/elfmz/far2l/issues/1900#issuecomment-2571637288

## Цвета в эмуляторе терминала Konsole

* <a name="konsole_problems"></a>**Неадекватные цвета far2l в эмуляторе терминала Konsole**:
    - проблема решена, начиная с сборки [2.6.4-2024-11-19-6aff2f5](https://github.com/elfmz/far2l/commit/6aff2f5b4dde2f47abc5d5a6df02be515f4160c7): **все новые цвета по умолчанию RGB и не конфликтуют с палитрами тем Konsole**
        - <sub>для существующих профилей, созданных ранее, можно перейти на текущие умолчания — нужно убить вашу текущую раскраску **F9**⇒Options⇒Files highlighting and sort groups / **F9**⇒Параметры⇒Раскраска файлов и группы сортировки и нажать **Ctrl+R** (кому жалко текущую раскраску — сохраните предварительно `~/.config/far2l/settings/colors.ini`)</sub>

    - **16 и 256-цветные цвета far2l не совместимы с палитрами большинства тем Konsole**:
    в Konsole по-умолчанию включена тема "Breeze", если ее поменять на другую, к примеру "Linux Colors" или "Green on Black", то цвета в far2l становятся адекватными (из всех тем, что есть в  Konsole, штуки 3-4 можно с far2l использовать):
        - <sub>в контекстном меню с экрана Konsole пункт "Edit Current Profile..." ⇒ вкладка Apperarance ⇒ таб "Color scheme & font" ⇒ выбрать тему "Linux Colors";</sub>
        - <sub>_в некоторых системах параметры встроенного профиля не редактируются_;</sub>
        - <sub>Konsole ⇒ "Открыть меню" ⇒ "Настройка" ⇒ "Создать новый профиль" (или "Управление профилями") ⇒ раздел "Внешний вид" ⇒ выбрать другую цветовую схему;</sub>
        - <sub>потом ещё можно: "Открыть меню" ⇒ "Настройка" ⇒ "Настроить Konsole" ⇒ "Профили" ⇒ выбрать созданный профиль ⇒ "Сделать основным".</sub>

<a name="macOS"></a>
# Особенности использования far2l под macOS

<sub>_Особенность сборок под macOS (спасибо за уточнение t.me/vitalyster): wxWidgets на маке рисуется нативно без иксов и зависимостей от иксов там нет вообще, тогда как TTY|Xi — наиболее "жирный" вариант, потому что требует иксы._</sub>

* <a name="macOS_keyboard"></a>**Особенность клавиатур в macOS**
    - клавиши **⌥ Option** соответствуют модификаторам **Alt**;
    - _far2l-GUI только_: обе клавиши **⌘ Command** работают как левый **Ctrl**, обе клавиши **^ Ctrl** — как правый **Ctrl** (см. [#2761](https://github.com/elfmz/far2l/issues/2761#issuecomment-2928007674), [код far2l-GUI](https://github.com/elfmz/far2l/blob/822f92982e6e681f09f99f4dc213992611e46e15/WinPort/src/Backend/WX/wxWinTranslations.cpp#L37));
    - клавиша **⌧ Clear** на цифровой клавиатуре переключает режим NumLock ([код far2l-GUI](https://github.com/elfmz/far2l/blob/822f92982e6e681f09f99f4dc213992611e46e15/WinPort/src/Backend/WX/wxWinTranslations.cpp#L614));
    - клавиша **0** на цифровой клавиатуре выполняет функцию **Insert**, когда NumLock выключен; 
    - на внешних windows-клавиатурах macOS меняет местами **Alt** и **Win** (считая что ближняя к пробелу клавиша слева — это **Command**, как на клавиатуре макбука);
    - см. также [клавиатурные макросы для урезанных клавиатур](#key_macros).

* Про интерпретатор [bash и zsh](#shell)

* <a name="macOS_workaround"></a>Костыль решения **проблемы macOS версии** при навязчивом регулярном **запросе разрешения при переходе по каталогам**:
    - Многим помогает
        ```shell
        sudo codesign --force --deep --sign - /Applications/far2l.app
        ```
        <sup>далее хватает 1 разрешения. Подробности и обсуждение: https://github.com/elfmz/far2l/issues/1754</sup>

* <a name="macOS_apppath"></a>Взаимодействие с другими программами (в частности плагин Image Viewer не находит ImageMagick convert, поставленный из brew)
    - причина: на маке .app обычно не знают про PATH из `.bashrc`/`.zshrc`
    - решение: вручную в `/etc/paths` добавить `/opt/homebrew/bin`, если его там нет


# <a name="usefulness"></a>Полезности
* **Помощь** самого far2l по **F1** внутри программы (при этом много разделов не актуализированы или описывают артефакты исходной windows версии far'а; [про артефакты и опечатки](https://github.com/elfmz/far2l/discussions/1249)).

* См. также [Оригинальные полезности far2l по сравнению с windows far](far2l-vs-windows-far)

* Серия (еже/полу)годовых обзоров достижений far2l от [unxed](https://github.com/unxed):
    - 26.04.2026 https://habr.com/ru/articles/1028064/ <sub>_far2l 2.8.0 в Ubuntu 26.04: новые классные фичи_</sub>
    - 05.02.2026 https://habr.com/ru/articles/993348/ <sub>_far2l и буфер обмена: ускоряем bracketed paste_</sub>
    - 04.02.2026 https://habr.com/ru/articles/992736/ <sub>_Как я делал перенос по словам в редакторе far2l_</sub>
    - 27.10.2025 https://opennet.ru/64120/ <sub>_Выпуск двухпанельного файлового менеджера far2l 2.7.0_</sub>
    - 27.09.2025 https://habr.com/ru/articles/951256/ <sub>_far2l: что нового за 2025й?_</sub>
    - 24.04.2025 https://habr.com/ru/articles/903796/ <sub>_far2l в Ubuntu 25.04: наконец-то GUI-версия из коробки_</sub>
    - 11.12.2024 https://opennet.ru/62386/ <sub>_В Debian testing добавлена графическая версия файлового менеджера far2l_</sub>
    - 06.10.2024 https://habr.com/ru/articles/845998/ <sub>_far2l в Ubuntu 24.04 LTS готов для повседневного использования_</sub>
    - 18.10.2023 https://habr.com/ru/articles/768328/ <sub>_far2l в Ubuntu 23.10_</sub>
    - 22.03.2023 https://habr.com/ru/articles/724118/ <sub>_Linux-порт Far Manager: новости весны 2023_</sub>
    - 09.11.2022 https://habr.com/ru/articles/698450/ <sub>_Linux-порт Far Manager: что нового за 2022й?_</sub>
    - 13.01.2022 https://habr.com/ru/articles/645475/ <sub>_Linux-порт Far Manager: теперь beta_</sub>
    - 12.01.2022 https://opennet.ru/56492/ <sub>_Доступна бета-версия порта файлового менеджера Far для Linux, BSD и macOS_</sub>
    - 05.12.2021 https://habr.com/ru/articles/593451/ <sub>_Линукс-порт Far Manager: что нового за 2021_</sub>
    - 20.10.2020 https://habr.com/ru/articles/524370/ <sub>_Линукс-порт Far Manager: прогресс за 4 года_</sub>
    - 18.10.2018 https://opennet.ru/49454/ <sub>_В linux-порт файлового менеджера Far2 добавлен консольный режим_</sub>
    - 16.08.2016 https://opennet.ru/44975/ <sub>_Пре-альфа версия порта Far Manager под Linux_</sub>

## <a name="run"></a>Запуск far2l

* **Запуск из консоли**:
    - `far2l` — если установлена версия с собранным **GUI** бекендом, то даже при запуске из эмулятора-терминала в графической среде запустится GUI-версия;
    - `far2l --tty` — запуск в консоли всегда именно консольной версии TTY|Xi;
    - `far2l --tty --nodetect=xi` — запуск минимальной консольной версии TTY;
    - если у Вас FAR2L-GUI скомпилирован и с **SDL** и с **WX**, то принудительный запуск **GUI|SDL**: `far2l --SDL`;
    - `far2l --help` — список ключей запуска, в том числе и FAR2L backend-specific options.
    - Запуск из консоли и **открытие** на панели **текущей директории**:
        + (спасибо за совет [ivanshatsky](https://github.com/ivanshatsky)): в `~/.config/far2l/settings/panel.ini` в секции `[Panel/Left]` или `[Panel/Right]` прописать `Folder=$PWD` (!) внимание: любое сохранение настроек перезапишет этот пункт и надо будет прописывать заново;
        + (спасибо за совет [unxed](https://github.com/unxed)): `far2l .` или `far2l --tty .` или `far2l --tty -cd .` (можно сделать короткий alias, например, `alias f='far2l --tty -cd .'` и дальше запускать просто по команде `f`).
    - Запуск **[портабельной версии](#portables)** надо с **двойным указанием первого параметра**, то есть `far2l_<что-то-там>.run -- --tty -cd .` (первый пустой параметр `--`, относится к самому архиву, а затем уже указываются последующие ключи, передающиеся внутрь в far2l).
    - Запуск из консоли и завершение с **изменением каталога терминала** <sub>(начиная с сборки [b59a0f1](https://github.com/elfmz/far2l/commit/b59a0f10e605b8b9fafe9f7d1aaf269219037c02) от 25.05.2025)</sub>:
        + запускать внутри bash как `source far2l-cd.sh` или `. far2l-cd.sh`, т.е. запускать скрипт именно в рамках текущего шелла (обычный запуск скрипта запускает его в подчиненном новом шелле, изменения каталога в котором не влияют на каталог родительского шелла) - подробности в [#2758](https://github.com/elfmz/far2l/issues/2758)

## Расположение far2l и файлов настроек

* <a name="FARHOME"></a>**Каталог с установленным far2l** — после запуска far2l определяет переменную `$FARHOME`, соответственно во внутреннем терминале быстрый переход к каталогу `cd $FARHOME`.

* <a name="config"></a>Расположение **персональных настроек far2l** и истории
    - по умолчанию far2l работает с настройками хранящимися в `~/.config/far2l` или в `$XDG_CONFIG_HOME/far2l`
        - при запуске ключ `-u` (или переменная окружения `$FARSETTINGS`) позволяет указать путь к произвольному расположению настроек:
            - `-u <path>` — в `path/.config/` (если path или $FARSETTINGS является полным путем)
            - `-u <identity>` — в `~/.config/far2l/custom/identity/` или в `$XDG_CONFIG_HOME/far2l/custom/identity/`
    - ныне все настройки хранятся в `.ini`-файлах <sub>(ранее настройки вслед за windows хранились в псевдореестре в каталогах `~/.config/far2l/REG`; компиляция с ключом `-DLEGACY=yes` добавляет код, который при старте far2l конвертирует настройки из REG в .ini)</sub>
    - некоторые файлы настроек (могут отсутствовать):
        ```
        - settings/config.ini — основной конфиг
        - palette.ini — цветовая палитра консоли фара 16-32 цвета
        - settings/farcolors.ini — цвета интерфейса (цвета окон, панелей, файлов до применения раскраски)
                                   (настраиваются через F9->Параметры->Цвета)
        - settings/colors.ini — раскраска файлов и группы сортировки + временные цвета (раньше хранил и цвета интерфейса)
                                (настраиваются через F9->Параметры->Раскраска файлов и группы сортировки)
        - settings/key_macros.ini — клавиатурные макросы [только far2l, в far2m вместо него Lua-макросы]
        - settings/user_menu.ini — главное меню пользователя (настраиваются через F9->Команды->Меню пользователя;
                                                              формат отличается от FarMenu.ini местных меню)
        - settings/associations.ini — ассоциации файлов (настраиваются через F9->Команды->Ассоциации файлов)
        - settings/bookmarks.ini — закладки на каталоги для быстрого перехода по RCtrl-0...9 или Ctrl-Alt-0...9
                                   (настраиваются через F9->Команды->Закладки на папки)
        - favorites — закладки в меню точек монтирования (дисков), которое по Alt-F1/F2
        - cp — принудительное выставление OEM и ANSI кодировок, переключаемых по F8 для просмоторщика и редактора
        - plugins — плагины
            - plugins/state.ini — кэш плагинов
            - plugins/NetRocks/sites.cfg — NetRocks sites
            - plugins/multiarc/custom.ini — добавление архиваторов командной строки
            - plugins/colorer/config.ini — пользовательский конфиг Far Colorer, сюда же удобно класть
                                           свои схемы colorer'а, которые будут применяться поверх базовых
                                           (требуют явного прописывания в настройках Far Colorer)
        - clipboard — bash-скрипт (должен иметь права выполнения chmod +x) для работы с буфером обмена,
                      если встроенные средства почему-то не получают доступ
        - notify.sh, open.sh, ps.sh, trash.sh, view.sh — пользовательские скрипты кастомизации,
                      вызываемые (при наличии) из базовых скриптов $FARHOME/open.sh и т.д.
        ```
        - про формат ini-файлов: https://github.com/elfmz/far2l/wiki/INI-files-format
        - `farcolors.ini` — цвета интерфейса (цвета окон, панелей, файлов на панелях до применения раскраски), <sub>введён, начиная с сборки [07fe3a8](https://github.com/elfmz/far2l/commit/07fe3a8b47e9e985108fd7beb7122cdcfbb46d47) от 15.02.2025; при отсутствии `farcolors.ini` цвета интерфейса пробуют браться из старого формата из `colors.ini`</sub>
         - `colors.ini` — раскраска файлов и групп сортировки и временные цвета из дилога цветов <sub>(до сборки [07fe3a8](https://github.com/elfmz/far2l/commit/07fe3a8b47e9e985108fd7beb7122cdcfbb46d47) хранил и цвета интерфейса)</sub>
        - про `favorites` см.: https://github.com/elfmz/far2l/issues/1379#issuecomment-1295961834
        - про `cp` подробнее [ниже](#cp)
        - про `plugins/NetRocks/sites.cfg` см.: https://github.com/elfmz/far2l/issues/874#issuecomment-758384645
        - про `plugins/multiarc/custom.ini`: [инструкция](https://github.com/elfmz/far2l/blob/master/plugins/multiarc/configs/plug/custom.ini.man.txt) и [пример](https://github.com/elfmz/far2l/blob/master/plugins/multiarc/configs/plug/custom.ini)
        - <a name="colorer_settings"></a>про `plugins/colorer`: <sub>пользовательские файлы синтаксиса можно класть куда угодно, главное **путь к ним указать в настройках плагина** (F9⇒Options⇒Plugins configuration / Alt+Shift+F9 ⇒ FarColorer ⇒ Custom... или в соотв. поля файла `~/.config/far2l/plugins/colorer/config.ini`), см. также общую, не привязанную к Линукс инструкцию https://colorer.github.io/advanced/custom/ </sub>
        - про `clipboard` подробности [выше](#clipboard_workaround)
        - про скрипты кастомизации:
            - <sub>`open.sh` — пользовательский скрипт для переопределения `EXEC_TERM=` — эмулятора терминала, используемого при **Shift-Enter** внутри `$FARHOME/open.sh`, если Вы хотите использовать отличный от системного из /etc/alternatives/x-terminal-emulator</sub>
            - <sub>`trash.sh` — переопределение действий при удалении в корзину, например, см. совет KDE-шникам: https://github.com/elfmz/far2l/issues/2049</sub>
            - <sub>сейчас в базовые скрипты `$FARHOME/*.sh` жестко зашит путь `~/.config/far2l/`, поэтому описанное выше переопределение расположения они не учитывают</sub>
        - примеры клавиатурных макросов см. ниже: про [Colorer](#colorer) и [Разные макросы](#key_macros)
        - в shmuz форке far2m классический формат макросов far2 (из файла `settings/key_macros.ini`) игнорируется; работают только Lua-макросы как в far3 (лежат в `Macros/scripts`, подробности в [macroapi_manual_linux.chm](https://github.com/shmuz/far2m/blob/master/luafar/manuals/macroapi_manual_linux.chm) )

<sub>_Note: редактировать файлы конфигов при **отключенном автосохранении** настроек в FAR'а или FAR должен быть не запущен_</sub>

## <a name="general"></a>Общие полезности

* **Стандартные фичи far** благополучно скрашивающие жизнь и в far2l:
    - **скопировать кусок экрана** в буфер обмена: `Alt-Ins` ⇒ стрелками переместится к нужной позиции ⇒ выделение при помощи `Shift`-стрелки (или мышью) ⇒ `Enter` или `Ctrl-Ins`
    - **быстрый переход на панели** к каталогу/файлу по имени через **Alt-буква** понимает подстановочные `*` и `?`, дальнейший перескок к удовлетворяющим критерию по **Ctrl-[Shift]-Enter**
    - **эскалация привилегий** — редактируешь конфиг в /etc, а при сохранении far2l если нужно запросит права рута (не надо заранее помнить и делать sudo).

* <a name="filter"></a>**Ctrl-Alt-F** — в истории (команд, папок, просмотра/редактирования файлов), пользовательском меню, меню выбора точек монтирования и т.п. — переключение в режим _быстрой фильтрации_, т.е. показывать только пункты, содержащие вводимый текст (_после включения режима фильтра в меню клавиши перестают выбирать пункты по выставленным hotkeys_).
    - для автоматического включения фильтрации в истории команд, папок, просмотра/редактирования файлов можно использовать следующие макросы (спасибо за совет [ivanshatsky](https://github.com/ivanshatsky)):
        + классические макросы для  far2l (дописывать в файл `~/.config/far2l/settings/key_macros.ini`):
            ```ini
            [KeyMacros/Shell/AltF8]
            Sequence=AltF8 CtrlAltF

            [KeyMacros/Shell/AltF11]
            Sequence=AltF11 CtrlAltF

            [KeyMacros/Shell/AltF12]
            Sequence=AltF12 CtrlAltF
            ```
        + lua-макросы для far2m (класть в каталог `~/.config/far2m/Macros/scripts`):
            ```lua
            Macro { description="Turn filter on in command/view/edit/folders histories";
              area="Shell Info Tree"; key="AltF8 AltF11 AltF12";
              action = function()
                Keys(mf.akey(1,1).." CtrlAltF")
              end;
            }
            ```

* <a name="PCRE"></a>Использование **регулярных выражений** ([PCRE](https://www.opennet.ru/base/dev/pcre_perl_intro.txt.html)) в группах файловых масок (доступны везде, где маски, в том числе и поиске имен файлов по **Alt-F7**): начиная с [#1395](https://github.com/elfmz/far2l/pull/1395) в группах файловых масок корректно работают регулярные выражения. Пример использования регистронезависимого расширения для картинок:

    ![изображение](https://user-images.githubusercontent.com/92621645/236518468-2b30aab2-0ccf-4192-adb7-45d1ac84c582.png)

    Синтаксис регулярных выражений почти полностью совпадает с перловыми регэкспами, подробнее см. в разделе помощи [Регулярные выражения для поиска](https://github.com/elfmz/far2l/blob/0c2a4226c263e8da3a6baba85464bb80649319b4/far2l/bootstrap/scripts/FarRus.hlf.m4#L4193) и [Regular expressions](https://github.com/elfmz/far2l/blob/0c2a4226c263e8da3a6baba85464bb80649319b4/far2l/bootstrap/scripts/FarEng.hlf.m4#L4045).

* <a name="CtrlQ"></a>**Ввод и поиск специальных символов** (конец строки и т.п.)
    - В любых полях ввода и редакторе после **Ctrl-Q** нажимаемая комбинация клавиш обрабатывается в строке как символ, например,
        - **Ctrl-Q**, **Enter** введет разрыв строки и отобразится как `♪`
        - **Ctrl-Q**, **Esc** отобразится как `←` и т.п.

        Это удобно при вводе в диалоговых окнах, в частности в полях поиска. 
    - Например, при поиске по файлам через **Alt-F7** поиск с текстом **пробел**, **Ctrl-Q**, **Enter** введёт ` ♪` и найдёт файлы, содержащие концы строк с пробелами.
    - Внутри редактора текста стандартный поиск/замена по **F7**/**Ctrl-F7** ищет только внутри каждой строки, соответственно для поиска текста около начала/конца строк использовать [регулярные выражения](https://github.com/elfmz/far2l/blob/0c2a4226c263e8da3a6baba85464bb80649319b4/far2l/bootstrap/scripts/FarRus.hlf.m4#L4193) (включается галочкой), например по шаблону `/\s$/` — пробелы в концах строк, `/^\s/` — пробелы в начале строк и т.п.
    - В поле замены для замены внутри редактора найденного по строкам фрагмента на многострочный текст помогает в нужных местах ввести разрыв строк через последовательность **Ctrl-Q**, **Enter**.

        <sub>В far2m поиск/замену на нескольких строках умеет lua-плагин **LF Search**.</sub>

* <a name="font"></a>**Изменение шрифта** far2l-GUI:
    - F9⇒Параметры⇒Настройки интерфейса⇒Выбрать шрифт (F9⇒Options⇒Interface settings⇒Change font)
    - Шрифт ttf 10x18 "FAR как в консоли windows": https://github.com/elfmz/far2l/issues/886

## Полезности на файловых панелях, ком.строке, терминале, меню перехода, истории

* Получить **имя/путь к файлу** с панелей:
    - вставка с **экранированием `\` в командную строку**:
        + **Ctrl-Enter** — _имя файла_ или **Ctrl-F** — _полный путь к файлу_ из активной панели, **Ctrl-Shift-Enter** — _имя файла_ или **Ctrl-;** — _полный путь к файлу_ из пассивной панели, **Ctrl-[** и **Ctrl-]** — _полный путь к каталогу_ из левой или правой панели;
        + если в имени/пути есть пробелы, кавычки и прочие подобные символы, то они экранируются слешом `\`, т.к. в Linux (в отличии от Windows) в именах допустимы любые символы (в том числе кавычки `"`) кроме `/`;
    - копирование **в буфер обмена без экранирования обратным слешом** в far2l:
        + **Ctrl-Ins** — _имя файла_ и **Ctrl-Alt-Ins** — _полный путь файла_ с активной панели (ну а затем куда угодно можно вставить через **Shift-Ins** или **Ctrl-V**).

* **Полезности встроенного терминала** — после скрытия обоих панелей (по **Ctrl-O**) в встроенном терминале доступы различные полезности (полный список: в far2l в помощи по F1 см. раздел _Терминал_ / _Terminal_, также https://github.com/elfmz/far2l/issues/150#issuecomment-278467291 ):
    - **Tab** — Автодополнение (на основе FAR2L)
    - **Shift-Tab-Tab** — Автодополнение (на основе bash)
    - **F3** или **Ctrl+Shift+F3** или **Ctrl+Shift+MouseScrollUp** — Терминал⇒Просмотр (вся история терминала в Просмотр — удобно для пролистывания длинного вывода)
    - **F4** или **Ctrl+Shift+F4** — Терминал⇒Редактор (вся история вывода терминала в Редактор)

        <sup>(в просмоторщик/редактор идёт временная копия терминала на момент нажатия F3 или F4 и может не включать дальнейшие изменения в терминале)</sup>
    - **F8** — Очистка истории терминала и экрана
    - _выделение мышью_ — сразу выделить и в буфер обмена
     (внимание! в отличии от **Alt-Ins** не требует дальнейших действий,
      а сразу при отпускании мыши закидывает в буфер обмена выделенный фрагмент
      ⇒ может быть нежданное затирание данных в буфере обмена)

* <a name="background_hints"></a> **Фоновый запуск программ, без блокировки терминала far2l**:
    - `program params &`: просто добавить в конце `&` (после пробела) — закроет программу после закрытия far2l;
    - `nohup program params &`: оставит программу запущенной после завершения far2l, но в текущем каталоге создаётся файл `nohup.out` c выводом проги;
    - `nohup program params >/dev/null 2>&1 &`: оставит программу запущенной после завершения far2l без лишнего вывода;
    - `setsid program params >/dev/null 2>/dev/null`: при использовании в примерах выше `&` некоторые программы при закрытии выводят в текущий терминал информацию о своём завершении — использование `setsid` позволяет избежать такого засорения вывода текущей программы.

* <a name="user_menu_hints"></a> **Запуск программ из пользовательского меню без блокировки терминала far2l**
    - `команды &`: при запуске разных GUI-программ, чтобы они не занимали терминал достаточно стандартно поставить в конце команды ` &` <sub>(см. нюансы в [предыдущем пункте](#background_hints))</sub>;
    - `$FARHOME/open.sh exec команды`: для запуска во внешнем терминале — обязательно `exec` как первый параметр для `open.sh` <sub>(внутри far2l `$FARHOME/open.sh` используется для запуска по **Shift**-**Enter**)</sub>.

* **Сохранение/исключение команд из сохранения в истории**:
    - в far2l история работает как [bash `$HISTCONTROL`](https://blog.programs74.ru/configure-history-in-linux/) с опциями `ignoredups` (не сохранять дубликаты подряд) и `erasedups` (вообще удалять дубликаты из истории);
    - для работы как `ignorespace` (начинающееся с пробела не попадает в историю) допишите `;" *"` в **F9⇒Параметры⇒Настройки автозавершения** ([источник](https://github.com/elfmz/far2l/issues/1626#issuecomment-1519181941))

* <a name="mc_types"></a>**Пометка символом типов файлов, каталогов, симлинков,... по аналогии с `mc` и `ls -F`**
    - настраивается через **F9⇒Параметры⇒Раскраска файлов и группы сортировки⇒Опциональный символ пометки**
    - начиная с сборки `2.6.3-2024-10-05-f9a1d3b8` является дефолтной раскраской по умолчанию

        ![image](https://github.com/user-attachments/assets/6f4b3938-ba4f-420d-b7e8-ee6993d4b36a)

        - для существующих профилей нужно убить вашу текущую раскраску F9⇒Options⇒Files highlighting and sort groups / F9⇒Параметры⇒Раскраска файлов и группы сортировки и нажать **Ctrl+R** (кому её жалко сохраните предварительно `~/.config/far2l/settings/colors.ini`)
        - быстрое глобальное переключение отображения маркеров на панелях через **Ctrl+Alt+M** или диалог F9⇒Panel settings

        - в текущей схеме по традиции windows far исполняемые файлы после получения маркера `*` **подсвечиваются по расширению** за счёт `[x] Continue processing` (о чем в списке групп "Раскраска файлов" свидетельствут пометка `↓`);
        - если Вы хотите, чтобы **все исполняемые** имели **единый цвет**, то для записи с маркером `*` **вы**ключите `[ ] Continue processing`.


        <details><summary>расшифровка символов по аналогии с man mc <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

        ```
        ! for broken
        * for executable files (with X mode)
        / for directories
        ~ for symbolic links to directories
        @ for links
        = for sockets
        - for character devices
        + for block devices
        | for pipes
        ```

        </details>

    - <details>
        <summary>пример самостоятельной настройки на скриншоте (именно в такой последовательности) <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

        ![image](https://github.com/user-attachments/assets/6e5463de-33c1-4e7b-af32-23978421065b)

        </details>

* **Быстрый переход к точке монтирования** файловой системы текущего каталога по **Ctrl-Alt-\\** (начиная с [сборки 26.10.2024](https://github.com/elfmz/far2l/commit/1e0607021c12bebb226ecec91f9817c4f064cbad), для более старых версий можно использовать макрос из https://github.com/elfmz/far2l/issues/2010#issuecomment-1975182538 )

* Показ/скрытие **точек монтирования в меню Перейти**
    - Если вы не видите смонтированной флешки в меню Перейти (**Alt**+**F1/F2**), проверьте **список исключений** в Настройках меню перехода (внутри **Alt**+**F1/F2** открывается по **F9**).
    - Например, по умолчанию туда включен шаблон `/run/*`. Если у вас udisks2 сконфигурирован монтировать съёмные устройства в папку `/run/media/$USER/`, вам нужно удалить подстроку `/run/*` из списка исключений. Затем вы можете добавить более узкие шаблоны, такие как `/run/user/*`, чтобы спрятать ненужные мусорные точки подключений из меню перехода (подробности в https://github.com/elfmz/far2l/issues/1933). <sub>Совет про общесистемное монтирование съёмных устройств в `/media` см. на [wiki.archlinux.org](https://wiki.archlinux.org/title/Udisks_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)#%D0%9C%D0%BE%D0%BD%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5_%D0%B2_/media_(udisks2)).</sub>

* Особенности обработки **символьных ссылок**:
    - `Системные параметры` ⇒ `[x] Сканировать символические ссылки`
    - `System settings` ⇒ `[x] Scan symbolic links`
    - Объяснение: https://github.com/elfmz/far2l/issues/165#issuecomment-255555031

## Полезности редактора, Colorer, просмоторщика

* <a name="far2ledit"></a> **Использование в качестве unix-редактора "по умолчанию"** (спасибо за совет [ivanshatsky](https://github.com/ivanshatsky)):
    - far2l можно прописать в переменной оболочки `EDITOR`, после чего far2l будет использоваться вместо стандартного `vi` при вызове всяких команд типа `sudo -e` или `crontab -e` или `vipw` (а также для редактирования описания при вызове `git commit` :)
    - для большинства программ достаточно указать `EDITOR="far2l -e"`
    - нюанс: `mc` не использует при вызове редактора ключ `-e` и в итоге просто запускает фар (возможно есть и другие такие исключения), поэтому на far2l можно использовать (или самостоятельно сделать) симлинк с именем `far2ledit`, и прописывать в переменной его, так он будет работать редактором без дополнительных ключей: `export EDITOR=farl2edit`.
    - в Debain/Ubuntu/...-дистрибутивах возможна регистрирация **far2ledit** в системе как один из редакторов через `sudo update-alternatives --install /usr/bin/editor editor /usr/bin/far2ledit 25` <sub>(число 25 приоритет, можете указать свой, смотреть уже настроенные в системе через `update-alternatives --query editor`)</sub>, а затем выбор по `select-editor`.


* <a name="cp"></a> **Выбор кодовых страниц по F8 в редакторе и просмоторщике**. Переключаемые по F8 OEM и ANSI кодовые страницы определяются на основе файла `~/.config/far2l/cp` (первая строка — OEM, вторая — ANSI) или, при его отсутствии, переменной среды `LC_CTYPE` (см. `DeduceCodepages()` в [WinPort/src/APIStringCodepages.cpp](https://github.com/elfmz/far2l/tree/master/WinPort/src/APIStringCodepages.cpp))
    - Способ 1: согласно https://github.com/shmuz/far2m/issues/16#issuecomment-1351763055
        > Создайте файл `~/.config/far2l/cp`, в нём поместите 2 строчки:
        > `866`
        > `1251`
        > Перезапустите Фар.
    - Способ 2: переопределить до запуска far переменную среды `LANG`
        - для запуска через ярлык — в файле `/usr/share/applications/far2l.desktop` отредактируйте строку `Exec=far2l` например для русских ANSI=1251 и OEM=866 на `Exec=env LANG=ru_RU.UTF8 far2l`.

* **Полезности редактора** (подробности: в far2l в помощи по **F1** см. раздел _Редактор_ / _Editor_)
    - **Alt-Клав.курсора** <sub>или тянуть левой кнопкой мыши, придерживая **Alt**</sub> — пометка вертикального блока.
    - **Alt-Shift-Клав.курсора** — пометка вертикального блока (**Shift** нужен, если используется NumLock клавиатура).
    - **Shift-F2** — пересохранение текущего документа с возможностью изменения _кодовой страницы_, _BOM_, _перевода строк_ (CR LF, CR, LF).
    - **F3** или **Alt-W** — переключение режима Перенос строк по пробелам <sub>(начиная с сборки [2.7.0-2025-11-03-0cfb04c](https://github.com/elfmz/far2l/commit/0cfb04cd928d820ce872c6202240728a22f5b100))</sub>.
    - **Ctrl-F3** — переключение режима Отображение номеров строк <sub>(начиная с сборки [2.7.0-2025-11-27-abb9156](https://github.com/elfmz/far2l/commit/abb91560a698d6cf941de149e6959500a8a4786f))</sub>.
    - **F5** — вкл/выкл отображения пробельных символов (пробелы, табуляции).
    - **Ctrl-F5** — смена для вновь вводимых **TAB** режима ввода: либо остаются **TAB**, либо меняются на заданное число пробелов (настраиваются через **Shift-F5** или **F9**/**Alt-Shift-F9** или на основе файлов `.editorconfig` см. https://editorconfig.org/ и https://github.com/elfmz/far2l/issues/1222 ).
    - <a name="colorer"></a>**Работа с парными скобками в редакторе** поддерживается на уровне плагина **FarColorer** (на основе [Colorer](https://github.com/colorer/Colorer-schemes)) и обладает вкусными возможностями доступными изначально лишь через F11⇒FarColorer. Для навешивания на эти возможности комбинаций клавиш (как прописано в помощи по FarColorer, но не работает) 

        + <details>
            <summary>классические-макросы для far2l <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

            добавить в `~/.config/far2l/settings/key_macros.ini` следующий код (спасибо за совет t.me/yfinkel):

            ```ini
            [KeyMacros/Editor/AltL]
            DisableOutput=1
            Sequence=F11 F 1
            Description=Editor->FarColorer->List types

            [KeyMacros/Editor/Alt[]
            DisableOutput=1
            Sequence=F11 F 2
            Description=Editor->FarColorer->Match pair

            [KeyMacros/Editor/Alt]]
            DisableOutput=1
            Sequence=F11 F 3
            Description=Editor->FarColorer->Select block

            [KeyMacros/Editor/AltP]
            DisableOutput=1
            Sequence=F11 F 4
            Description=Editor->FarColorer->Select pair

            [KeyMacros/Editor/Alt;]
            DisableOutput=1
            Sequence=F11 F 5
            Description=Editor->FarColorer->Outliner list

            [KeyMacros/Editor/Alt']
            DisableOutput=1
            Sequence=F11 F 6
            Description=Editor->FarColorer->Errors list

            [KeyMacros/Editor/AltK]
            DisableOutput=1
            Sequence=F11 F 7
            Description=Editor->FarColorer->Select region

            [KeyMacros/Editor/AltO]
            DisableOutput=1
            Sequence=F11 F 8
            Description=Editor->FarColorer->Find Function
            ```

            </details>

        + <details>
            <summary>lua-макросы для far2m <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

            класть в каталог `~/.config/far2m/Macros/scripts`, например, в файл `Colorer.lua` (спасибо [bigvax](https://github.com/bigvax)):

            ```lua
            Macro {
            	description="Colorer: Список типов";
            	area="Editor";
            	key="AltL";
            	action=function()
            		Keys("F11 F 1")
            	end;
            }

            Macro {
            	description="Colorer: Найти парную скобку";
            	area="Editor";
            	key="Alt[";
            	action=function()
            		Keys("F11 F 2")
            	end;
            }

            Macro {
            	description="Colorer: Выделить блок со скобками";
            	area="Editor";
            	key="Alt]";
            	action=function()
            		Keys("F11 F 3")
            	end;
            }
            Macro {
            	description="Colorer: Выделить блок между скобок";
            	area="Editor";
            	key="AltP";
            	action=function()
            		Keys("F11 F 4")
            	end;
            }

            Macro {
            	description="Colorer: Список функций";
            	area="Editor";
            	key="Alt;";
            	action=function()
            		Keys("F11 F 5")
            	end;
            }

            Macro {
            	description="Colorer: Список ошибок";
            	area="Editor";
            	key="Alt'";
            	action=function()
            		Keys("F11 F 6")
            	end;
            }

            Macro {
            	description="Colorer: Выбрать текущий регион";
            	area="Editor";
            	key="AltK";
            	action=function()
            		Keys("F11 F 7")
            	end;
            }

            Macro {
            	description="Colorer: Найти функцию";
            	area="Editor";
            	key="AltO";
            	action=function()
            		Keys("F11 F 8")
            	end;
            }
            ```

            </details>

        <sup>См. также про [настройки colorer](#colorer_settings).</sup>

    - <a name="colorer_large_quick"></a> **Colorer** и **большие файлы**
        + для экономии ресурсов Colorer при открытии файла обрабатывает только **первые 6000 строк файла**
            - возможна настройка через диалог **F9**⇒Options⇒Plugins configuration⇒FarColorer⇒[ Scheme settings ]:
                - обязательно выбрать `Scheme other: default type`, чтобы применилось глобально <sub>(default — это фактически настроки по умолчанию, от него наследуются все остальные типы)</sub>
                - изменить параметр `backparse`
                  <img width="199" height="187" alt="изображение" src="https://github.com/user-attachments/assets/184af672-fddf-47c8-811a-c235a4e3bf91" />

            - <sub>возможна настройка через задание пользовательского `hrcsettings.xml` (скопировать из `$FARHOME/Plugins/colorer/plug/hrcsettings.xml`, например, в `~/.config/far2l/plugins/colorer` и прописать в настройках Colorer), в котором заменить число в строке `<param name="backparse" value="6000"`, см. https://colorer.github.io/advanced/hrcsettings/ </sub>
        + если в файле больше 6000 строк, то при переходе на них раскраска Colorer работает как бы в фоне - в рамках общего/одного потока far - и чтобы в far был отзывчивым, там идут прерывания (вроде ждем события от far2l c типом idle и на каждое такое событие разбирается условно 500 строк) - выглядит это медленным;
        + для принудительной раскраски всего большого файла из редактора в меню плагина Colorer F11⇒FarColorer⇒ **9 Update highlighting** / **9 Обновить раскраску**; при этом запускается разбор файла без прерываний на другие действия (**редактор подвисает**).

* **Полезности просмотрощика** (подробности: в far2l в помощи по F1 см. раздел _Программа просмотра: клавиши управления_ / _Viewer: control keys_)
    - **Ctrl-F7** — grep фильтр (временная фильтрация содержимого просматриваемого файла, используя UNIX-овую утилиту `grep`).
    - **F5** — просмотр в processed mode, позволяющий получить информацию о файле (текстовое представление PDF'ки или технические данные об изображении); для изображений также при наличии внешних программ (`chafa` и т.п.) полноцветный показ самой картинки (к сожалению, размеры отображения ограничены настройками терминала и разрешение картинки очень низкокачественное).

## Макросы

* <a name="key_macros"></a>**Разные макросы и кастомизации** (клавиатурные макросы дописывать в файл `~/.config/far2l/settings/key_macros.ini`, затем закрыть и открыть far2l):
    - (!) _Оригинальную инструкцию про макроязык far2 см. в [far 2 encyclopedia](#encyclopedia)_
    - костыль по вызову внешних программ сравнения выбранных на панелях файлов (спасибо [bigvax](https://github.com/bigvax)): https://github.com/elfmz/far2l/issues/1042#issuecomment-983533025
    - костыль подсветки как выполняемых только с атрибутом X (по умолчанию также по списку расширений): https://github.com/elfmz/far2l/issues/1377#issuecomment-1304708792
    - альтернативный режим панели файлов (спасибо [bigvax](https://github.com/bigvax)): https://github.com/elfmz/far2l/discussions/1300

    - Lynx style motion и разные макросы от [bigvax](https://github.com/bigvax): https://github.com/elfmz/far2l/discussions/1146

    - макросы для работы с выделением и для навигации по папкам от [michel-nk](https://github.com/michel-nk): https://github.com/elfmz/far2l/discussions/2266

    - Lynx-like motion <sub>(использованы функции из https://api.farmanager.com/ru/macro/macrocmd/prop_func/panels.html и дублирование макросов для обычных стрелок и NumPad-ных)</sub>:
        ```ini
        [KeyMacros/Shell/Left]
        Description=Lynx-like motion: left (from .. to parent)
        DisableOutput=1
        EmptyCommandLine=1
        Sequence=$If (APanel.Visible && APanel.Current=="..") CtrlPgUp $Else Left $End

        [KeyMacros/Shell/Num4]
        Description=Lynx-like motion: numpad-left (from .. to parent)
        DisableOutput=1
        EmptyCommandLine=1
        Sequence=$If (APanel.Visible && APanel.Current=="..") CtrlPgUp $Else Num4 $End

        [KeyMacros/Shell/Right]
        Description=Lynx-like motion: right (inside directory)
        DisableOutput=1
        EmptyCommandLine=1
        Sequence=$If (APanel.Visible && APanel.Folder && APanel.Current!="..") CtrlPgDn $Else Right $End

        [KeyMacros/Shell/Num6]
        Description=Lynx-like motion: numpad-right (inside directory)
        DisableOutput=1
        EmptyCommandLine=1
        Sequence=$If (APanel.Visible && APanel.Folder && APanel.Current!="..") CtrlPgDn $Else Num6 $End
        ```
        
    - <a name="key_macros4keyboards"></a>клавиатурные макросы **для урезанных клавиатур** (без **Grey NumPad** и, например, в MacBookPro 13" клавиатура не имеет **Ins** и т.п.)
        - https://github.com/corporateshark/far2l-macros/issues/6

        - начиная с сборки [2.6.4-2024-08-12-94a39f63](https://github.com/elfmz/far2l/commit/94a39f63d6ea7a3b5f338d280f02cecb14fc4f0b) при пустой командной строке обычные клавиши `+`, `-` и `*` рабатывают для пометки группы соответствуя __Gray +__, __Gray -__ и __Gray *__, однако для Ctrl+__Gray +__ и Ctrl+__Gray -__ таких аналогов из коробки не заложено;
        - макросы аналогично клавишам **Ctrl** + Grey NumPad **+** и **-** (<sub>Ctrl+= как аналог Ctrl+__Grey+__ и Ctrl+- как аналог Ctrl+__Grey-__</sub>):
            ```ini
            [KeyMacros/Shell/Ctrl=]
            Description=Select files with the same name as the current file current file
            DisableOutput=1
            Sequence=CtrlAdd

            [KeyMacros/Shell/Ctrl-]
            Description=Deselect files with the same extension as the current file
            DisableOutput=1
            Sequence=CtrlSubtract
            ```
        - в качестве **Ins** использовать **пробел** (только на панелях)
            ```ini
            [KeyMacros/Shell/Space]
            DisableOutput=1
            EmptyCommandLine=1
            NoSendKeysToPlugins=1
            Sequence=Num0
            ```
        - в качестве **Ins** использовать **Ctrl-Shift-T** (везде, в том числе и в меню по **F2**)
            ```ini
            [KeyMacros/Common/CtrlShiftT]
            DisableOutput=1
            Sequence=Ins
            ```

        - альтернатива **F1**...**F10** в виде **Alt+1**...**Alt+0** (на практике может быть удобнее для клавиатур, где ряд функциональных клавиш доступен только через **Fn**), в чистом терминале также соответствует последовательному нажатию **Esc,цифра** как традиционно в mc (подробности и обсуждение https://github.com/elfmz/far2l/issues/2317#issuecomment-2256927220):
            ```ini
            [KeyMacros/Common/Alt1]
            Sequence=F1
            Description=Alt+1 as alternative to F1

            [KeyMacros/Common/Alt2]
            Sequence=F2
            Description=Alt+2 as alternative to F2

            [KeyMacros/Common/Alt3]
            Sequence=F3
            Description=Alt+3 as alternative to F3

            [KeyMacros/Common/Alt4]
            Sequence=F4
            Description=Alt+4 as alternative to F4

            [KeyMacros/Common/Alt5]
            Sequence=F5
            Description=Alt+5 as alternative to F5

            [KeyMacros/Common/Alt6]
            Sequence=F6
            Description=Alt+6 as alternative to F6

            [KeyMacros/Common/Alt7]
            Sequence=F7
            Description=Alt+7 as alternative to F7

            [KeyMacros/Common/Alt8]
            Sequence=F8
            Description=Alt+8 as alternative to F8

            [KeyMacros/Common/Alt9]
            Sequence=F9
            Description=Alt+9 as alternative to F9

            [KeyMacros/Common/Alt0]
            Sequence=F10
            Description=Alt+0 as alternative to F10
            ```            

    - переход на неактивной панели не только в тот же каталог, но и позиционирование курсора на тот же файл, что и в исходной панели (в примере навешено на **Alt-]**)
        ```ini
        [KeyMacros/Shell/Alt]]
        DisableOutput=1
        Sequence=Tab Ctrl\ CtrlPgUp - Tab $If (((APanel.Bof && APanel.Root) || ! APanel.Bof) && PPanel.Visible) Panel.SetPath(1,PPanel.Path,APanel.Current) $Else $End
        ```

    - пример вызова плагина по имени (к сожалению GUID плагина добавлены только с far3)
        ```ini
        [KeyMacros/Shell/AltC]
        DisableOutput=1
        Sequence=F11 $If (Menu.Select("Advanced compare",3) || Menu.Select("Расширенное сравнение",3)) Enter $Else Esc MsgBox("Warning","Advanced compare plugin is not installed!",1) $End
        ```

    - поиск в панелях аналогично MC по нажатию **Ctrl-S**
        ```ini
        [KeyMacros/Shell/CtrlS]
        DisableOutput=1
        Sequence=Alt0 BS
        ```

    - XLAT переконвертация выделенного фрагмента или последнего слова по **Ctrl**+**Shift**+**X**
        ```ini
        [KeyMacros/Shell/CtrlShiftX]
        DisableOutput=1
        NotEmptyCommandLine=1
        Sequence=$If (Selected) $XLat $Else CtrlShiftLeft $XLat CtrlRight $End
        Description=XLat selected text or last word

        [KeyMacros/Common/CtrlShiftX]
        DisableOutput=1
        Sequence=$If (Selected) $XLat $Else CtrlShiftLeft $XLat CtrlRight $End
        Description=XLat selected text or last word
        ```
        <sup>т.к. `NotEmptyCommandLine` применимо только к области Shell, то для корректного действия и на панелях и в остальных (редакторе, полях ввода диалогов,...) приходится делать 2 макроса.</sup>

## <a name="NetRocks"></a>Полезности и особенности NetRocks

* Вход на удаленный сервер через NetRocks и затем запуск там far2l позволяет посредством **TTY|F режима** полноценно передавать ему комбинации клавиш и в обе стороны буфер обмена (см. [выше](#ttyf))

* <a name="NetRocks-SFTP"></a>**Скорость NetRocks-SFTP**:
    - На **скорость NetRocks-SFTP** заметно влияет настройка:
    `Site connection settings ⇒ Protocol options ⇒ Max read block size, bytes`.
    По умолчанию 32768, а это очень малое значение, попробуйте поставить, например, 131072.
    - Еще, если в настройке `Site connection settings ⇒ Extra options ⇒ Keepalive, seconds` стоит не 0, то потери скорости.

* <a name="NetRocks2old"></a> Соединение из **NetRocks** с **старыми серверами**
    - на некоторые старые сервера вход получается только при выставленном в `[ Protocol options ]` ⇒ `Authentication:` ⇒ `Interactive login` / `[ Настр. протокола ]` ⇒ `Авторизация:` ⇒ `Интерактивный логин`

* <a name="copy_background"></a>**Фоновое копирование** можно осуществлять через протокол `file` из NetRocks Plugin:
    - фоновое копирование/перемещение добавлено в far2l, начиная с начиная с версии far2l от 09.10.2026, commit [3fd7608](https://github.com/elfmz/far2l/commit/3fd7608443e8d45c78d0b0f3c04406b6e5134c5c)
    - фоновое копирование в NetRocks было изначально:
        > небольшой лайфхак: far2l не умеет в фоновое копирование, а NetRocks - умеет. А еще NetRocks имеет псевдопротокол file:
Так вот, если сейчас в far2l консоли набрать file: - то в панели откроется NetRocks'овый обзор ФС, не сильно не отличающийся от обычного. Но если оттуда начать копирование - то откроется окно "скачивания" NetRocks. С возможностью вывода в фон.

        (источник: https://github.com/elfmz/far2l/issues/247#issuecomment-493710827 )

        > А как мониторить/прерывать фоновое копирование?

        > фоновое копирование - там пункт появляется в F11. Или через F9/Options/Plugins configuration

        (источник: https://github.com/elfmz/far2l/issues/247#issuecomment-493738355 )

* <a name="NetRocks_CascadeSSH"></a>**Каскадное SSH соединения в NetRocks Plugin**:
    + Вопрос: есть ssh до сервера а, а с него ссш до сервера б, реально ли нетроксу объяснить как ходить на сервер б?

    + <details>
        <summary>Ответ <sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

        - В файле `~/.ssh/config` надо указать цепочку серверов для соединения таким образом <sub>(Hostname может быть не только IP адресом, но и именем, которое знает "прокси" хост)</sub>
            ```SSH Config
            Host test2.domain
             IdentityFile ~/.ssh/id_rsa.test1
             Hostname 1.2.3.4
             ProxyJump user1@test1.tld:22

            Host test3.abc
             IdentityFile ~/.ssh/id_rsa.test2
             Hostname 5.6.7.8
             ProxyJump user2@test2.domain:22
            ```            
        - цепочка соединений здесь такая:
            ```
            ( test2.domain ): myhost == >> test1.tld:22 == >> 1.2.3.4
            ( test3.abc ): myhost == >> test2.domain:22 == >> 5.6.7.8
            ```
        - проверяйте в командной строке с помощью ssh клиента
            ```shell
            ssh -v user3@test3.abc
            ```
            заодно подтвердите по "отпечаткам" хостов, что доверяете им
        - затем тот же самый хост
            `user3@test3.abc`
            прописывайте в NetRocks плагине или в других ssh / sftp клиентах.

    </details>

* <a name="rclone"></a>**Использование rclone в NetRocks** для различных протоколов (Amazon S3, etc):
    https://github.com/elfmz/far2l/issues/1816#issuecomment-2267081585

    - <details>
        <summary><sub>[<i>нажмите, чтобы развернуть/скрыть</i>]</sub></summary>

        1. Устанавливаем rclone: `sudo apt install rclone`
        2. Настраиваем подключение, запоминаем его имя (name): `rclone config`
        3. Создаем в домашней папке два скрипта:
            - `nr_rclone_up.sh`
                ```shell
                #!/bin/sh
                if [ "$SINGULAR" = 1 ] ; then 
                	rclone serve sftp "$EXTRA": --user "$USER" --pass "$PASSWORD" --addr :"$PORT" >/dev/null 2>&1 &
                	sleep 3
                	echo $! >"$STORAGE"
                fi
                ```
                Для быстрых соединений `sleep 3` можно заменить на `2` или `1`. Для медленных — увеличить.
            - `nr_rclone_down.sh`
                ```shell
                #!/bin/sh
                if [ "$SINGULAR" = 1 ] && [ -r "$STORAGE" ]; then 
                	kill $(cat "$STORAGE") 
                	unlink "$STORAGE"
                fi
                ```
        4. Ставим им право на выполнение: `chmod +x nr_rclone*`
        5. Создаем новое соединение в **NetRocks**:

            - **Протокол**: `sftp`

            - **Хост**: `localhost`

            - **Порт**: `2022`

            - **Режим входа**: `сохраненный пароль (saved password)`

            - **Имя пользователя**: `1111` (любое не пустое, на самом деле)

            - **Пароль**: `1111` (любой не пустой, на самом деле)

            - Идём в **Extra options**

                - **Command to execute on connect**: `~/nr_rclone_up.sh`

                - **Command to execute on disconnect**: `~/nr_rclone_down.sh`

                - **Extra string passed to command**: `имя (name)` вашего соединения rclone с шага b.

            Сохраняем всё. Подключаемся. Пользуемся.

        Для каждого дополнительного соединения rclone указываем другой свободный порт: `2022`, `2023` и т.д. Это позволяет запускать несколько облачных источников одновременно. И копировать между ними, если открыты в разных панелях.

    </details>


# <a name="keys"></a> Выборочный список **комбинаций клавиш** far2l
(подробнее см. в far2l по **F1** в **помощи**)
```
Везде:
* Ctrl-Alt-Shift — Временно убрать обе панели / текущий диалог и т.п.
                   (работает до тех пор, пока удерживаем эти клавиши)
* Alt-F9 или Alt-Enter — окно во весь экран (не все терминалы поддерживают)
* Alt-Ins — скопировать кусок экрана в буфер обмена:
    Alt-Ins ⇒ [стрелки/Home/End/PgUp/PgDown] — переместится к нужной позиции
            ⇒ Shift-[стрелки/Home/End/PgUp/PgDown] (или мышью) — выделение куска экрана
            ⇒ Enter или Ctrl-Ins — копирование выделенного в буфер обмена
* F1 — помощь
* F11 — список и запуск доступных плагинов (свой различный список для панелей/просмоторщика/редактора)
* F12 — список и переключением между открытыми внутри far2l окна/экранами
                                (панели, файлы в редакторе/просмотрощике)
* Ctrl-Tab и Ctrl-Shift-Tab — переключением между окнами/экранами в прямом и обратном порядке
                  [окно терминала по Ctrl-O не считается отдельным экраном, а идёт как панели,
                   однако, открытое в нём по F3 или F4 есть отдельный экран временной копии терминала]

Внутри помощи:
* Alt-F1 или BS — переход на предыдущую страницу
* Shift-F2 — переход к темам помощи по внешним модулям (plugins)
* Shift-F1 — содержание помощи
* F7 — поиск по помощи (отображает разделы справки, содержащие искомый фрагмент текста)
    В зависимости от текущей страницы Shift-F1 и F7 работают 
    либо с помощью основного far, либо выбранного плагина

На панелях:
* Enter — Запуск (в консоли far), смена каталога, вход в архив
* Shift-Enter — Запуск в отдельном окне, открытие каталога средствами оболочки

* Ins или Shift-Down — пометить/снять пометку файла и сдвинуться вниз
* Shift-Up — пометить/снять пометку файла и сдвинуться вверх

* Ctrl-\ — Сменить каталог на корневой (/)
* Ctrl-Alt-\ — Сменить каталог на точку монтирования файловой системы текущего каталога
* Ctrl-` — Сменить каталог на домашний (~)
* Ctrl-PgDn — Смена каталога, вход в архив
* Ctrl-Shift-PgDn — аналогично Ctrl-PgDn + для symlink переход к расположению оригинального файла
* Ctrl-PgUp — Перейти в каталог уровнем выше (из корня в меню точек монтирования / файловых плагинов)
* Ctrl-Shift-PgUp — если ранее был переход по Ctrl-Shift-PgDn на symlink, то возврат к symlink

* Ctrl-J, Ctrl-Enter — Вставить имя файла из активной панели (с экранированием)
* Ctrl-Shift-Enter — Вставить имя файла из пассивной панели (с экранированием)
* Ctrl-[ и Ctrl-] — Вставить полный путь к текущему каталогу из левой или правой панели (с экранированием)
                    [действуют также в редакторе и диалоговых окнах без экранирования]
* Ctrl-F — Вставить полное имя файла из активной панели (с экранированием)
* Ctrl-; — Вставить полное имя файла из пассивной панели (с экранированием)
* Ctrl-Ins — Копирование имени файла из активной панели в буфер обмена (без экранирования)
* Ctrl-Alt-Ins — Копирование полного пути из активной панели в буфер обмена (без экранирования)

* Ctrl-E — Предыдущая команда (в командной строке)
* Ctrl-X — Следующая команда (в командной строке)
* Ctrl-Y — Очистить командную строку
* Alt-F8 — Показать историю команд
* Alt-F11 — Показать историю просмотра и редактирования
* Alt-F12 — Показать историю папок

* Ctrl-Up, Ctrl-Down — Изменить высоту панелей
                     — История в строках редактирования диалогов
* Ctrl-Shift-Up, Ctrl-Shift-Down — Изменить высоту текущей панели
* Ctrl-Left, Ctrl-Right — Изменить ширину (при пустой командной строке)

* Alt-Left, Alt-Right, Alt-Home, Alt-End — Прокрутка длинных имён и описаний

* Alt-буква — быстрый переход на панели к каталогу/файлу по имени понимает подстановочные * и ?,
              дальнейший перескок к удовлетворяющим критерию по Ctrl-[Shift]-Enter

В истории (команд, папок, просмотра/редактирования файлов),
пользовательском меню, меню выбора точек монтирования и т.п.
* Ctrl-Alt-F — переключение в режим быстрой фильтрации,
               т.е. показывать только пункты, содержащие вводимый текст
* Ctrl-F10 — Позиционировать на активной панели в каталог и, по возможности, на файл текущего пункта истории
* Ctrl-T — Переключение вида истории:
           - с строками дат + колонка времени
           - с строками дат (как в far3)
           - просто история (как в far2)

В встроенном терминале (после скрытия обоих панелей по Ctrl-O):
* Tab — Автодополнение (на основе FAR2L)
* Shift-Tab-Tab — Автодополнение (на основе bash)
* F3 или Ctrl+Shift+F3 или Ctrl+Shift+MouseScrollUp — Терминал->Просмотр
     (вся история терминала в Просмотр — удобно для пролистывания длинного вывода)
* F4 или Ctrl+Shift+F4 — Терминал->Редактор
     (вся история вывода терминала в Редактор)
  [в просмоторщик/редактор идёт временная копия терминала на момент нажатия F3 или F4 
   и может не включать дальнейшие изменения в терминале]
* F8 — Очистка истории терминала и экрана
* выделение мышью — сразу выделить и в буфер обмена
   (внимание! в отличии от Alt-Ins не требует дальнейших действий, 
    а сразу при отпускании мыши закидывает в буфер обмена выделенный фрагмент
    ⇒ может быть нежданное затирание данных в буфере обмена)
* Ctrl+Alt+Z — освобождение терминала = отправка в фон запущенной
               в текущий момент в терминале команды (возврат через F12)

В редакторе:
* Ctrl-Up или Ctrl-Down — Прокрутка экрана вверх / вниз
                          (текст в редакторе должен быть длиннее высоты экрана)
* Ctrl-Left и Ctrl-Right — Перескок по словам влево/вправо
* Ctrl-Shift-Left и Ctrl-Shift-Right — Пометка по словам влево/вправо
* Alt+[стрелки/Home/End/PgUp/PgDown] — Пометка вертикального блока
* Alt+Shift+[стрелки/Home/End/PgUp/PgDown] — Пометка вертикального блока
                                             (Shift нужен, если используется NumLock клавиатура)
* Alt-BS, Ctrl-Z — Undo
* Ctrl-Shift-Z — Redo
* Ctrl-L — Запретить модификацию редактируемого текста (полезно для просмотра с подсветкой синтаксиса)
* F7 — Поиск
* Shift-F7 — Продолжить поиск
* Alt-F7 — Продолжить поиск в обратном направлении
* Ctrl-Shift-B — Show/Hide status line
* Shift-F2 — Сохранить файл как (с возможностью изменить кодировку, BOM, символы перевода строк и т.п.)
* F5 — вкл/выкл отображения пробельных символов (пробелы, табуляции).
* Ctrl-F5 — смена для вновь вводимых TAB режима ввода:
            либо остаются TAB, либо меняются на заданное число пробелов
            (настраиваются через Shift-F5 или F9/Alt-Shift-F9 или на основе файлов .editorconfig)
* Ctrl-F — Вставить полное имя редактируемого файла (без экранирования)
* Ctrl-[ и Ctrl-] — Вставить полный путь к текущему каталогу из левой или правой панели (без экранирования)
* Ctrl-F10 — Позиционировать на активной панели в каталог и текущий редактируемый файл (без выхода из редактора)
```

# <a name="portables_nuance"></a>Особенности работы с portable-сборками

* Все выкладываемые в настоящий момент на https://github.com/spvkgn/far2l-portable/releases и https://github.com/spvkgn/far2m-portable/releases сборки собраны:
    - **Portable** (_with TTY X/Xi backend_) — на основе **TTY|Xi** под соответствующую платформу (aarch64, amd64, i386); в сборках опции «одиночное нажатие ESC», «поддержка OSC 52» и «автосохранение настроек» включены по умолчанию (собраные, используя musl, или, используя glibc).
    - **AppImage** (_with GUI|WX and some extra plugins_) — на основе **GUI|WX** — _не работает эскалация привилегий_<sub>, т.к. вызов `sudo` невозможен из-за ограничений FUSE, см. https://github.com/AppImageCrafters/AppRun/issues/64#issuecomment-2091079799 </sub>.
    - **AppImage** и портативный **far2l...-glibc.run** содержат внутри себя и [arclite](./far2l:-Arclite-or-MultiArc) и свежий собранный **7z.so**, остальные портативные не содержат плагина **arclite**.

* Portable-сборка является файлом с именем `far2l_<что-то-там>.run`, который при запуске разворачивается в `/tmp` и затем стартует **корректно увязывая** относительные пути ко всем интегрированным в архив библиотекам
    - брать `<что-то-там>` соответствующий выводу в вашей системе команды `uname -m`, т.е. `far2l_$(uname -m).run.tar`. Например, `far2l_x86_64.run.tar`
    - для запуска либо должны быть выставлены права на выполнение файла `chmod +x far2l_<что-то-там>.run` или пускать явно через `sh ./far2l_<что-то-там>.run`;
    - `/tmp` также должен быть смонтирован в систему с правами выполнения файлов на нём;
    - `./far2l_<что-то-там>.run --target ./far2l` — запуск с распаковкой в директорию `far2l` вместо `/tmp`;
    - `./far2l_<что-то-там>.run --help` — список ключей запуска распаковщика.

* Запуск **портабельной версии** с параметрами: надо с **двойным указанием первого параметра**, то есть `far2l_<что-то-там>.run -- --nodetect=xi -cd /` (первый пустой параметр `--`, относится к самому архиву, а затем уже указываются последующие ключи, передающиеся внутрь в far2l).

* По умолчанию **хранит настройки** где и [обычная](#config) в `~/.config/far2l`, но можно при запуске в командной строке задать, например,
`./far2l_<что-то-там>.run -- -u $(pwd)/far2l_profile` будет сохранять все настройки в папку far2l_profile внутри текущей.

* Если Вы скопировали **развернутую портабельную версию**, то в этом случае 
    - запускать распакованный `./far2l` ОБЯЗАТЕЛЬНО только, когда ТЕКУЩИМ КАТАЛОГОМ является каталог с `./far2l` (иначе не сработают относительные пути);
    - обходной путь — запускать через **far2l.sh**
        ```shell
        #!/bin/bash
        pushd "$(pwd)"
        cd "$(dirname "$0")"
        chmod +x lib/ld-linux*
        chmod +x far2l
        chmod +x far2l_sudoapp
        chmod +x far2l_askpass
        find . -type f -iname "*far-plug*" -exec chmod +x {} \;
        find . -type f -iname "*.broker" -exec chmod +x {} \;
        ./far2l
        popd
        ```
    > Portable версия тащит в себе собственный загрузчик, возможно отличный от системного (потому что к нему привязана собственная версия Си-библиотеки `libc`, а к ней — все остальные используемые portable-версией библиотеки), а указать путь к кастомному загрузчику в бинарнике можно только относительно текущей папки.