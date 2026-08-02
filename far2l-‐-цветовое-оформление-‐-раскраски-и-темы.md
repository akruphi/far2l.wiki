# Переключение цветового оформления  — раскраски и темы

Начиная с сборки [2.7.0-2026-02-18-2675dd5f](https://github.com/elfmz/far2l/commit/2675dd5f1112052f62fc8dfaec4f3d901b006086),
**быстрое переключение тем** доступно через

**F9**->Options->Colors / **F9**->Параметры->Цвета.

Переключение тем работает **только с RGB-цветами интерфейса** <sub>(**не меняются**: _цвета палитры_, _цвета раскрасок имен файлов_ на панелях и _цвета подсветки синтаксиса FarColorer_ в редакторе).</sub>

# Ручное управление цветами

Настроенные цвета и раскраски можно передавать, используя сохраненные в файлах из профиля пользователя <sub>(расположены в `~/.config/far2l/` или `$XDG_CONFIG_HOME/far2l/`)</sub>:
* `palette.ini` — цветовая палитра консоли фара 16-32 цвета
* `settings/farcolors.ini` — цвета интерфейса (цвета окон, панелей, файлов на панелях до применения раскраски) <sub>[настраиваются через **F9**⇒Параметры⇒Цвета]</sub>
* `settings/colors.ini` — раскраска имен файлов и групп сортировки и временные цвета из диалога цветов <sub>[настраиваются через **F9**⇒Параметры⇒Раскраска файлов и группы сортировки]</sub>
* `plugins/colorer/*` — настройки плагина FarColorer <sub>[настраиваются в редакторе: **F11**⇒FarColorer⇒Настройка⇒"Цветовой стиль"]</sub>

# Импорт цветовых схем из windows far
* из windows far2: https://github.com/unxed/far2ltricks/blob/main/misc/far2l_import.pl
* из windows far3: https://github.com/elfmz/far2l/discussions/2927

# Online подбор раскрасок под windows far3
https://deejayy.github.io/far-color-configurator/

# Известные схемы для far2l
* темная тема от unxed: https://github.com/unxed/far2ltricks/tree/main/themes
* темная тема от VVakko: https://github.com/elfmz/far2l/discussions/2927
* темная тема от sclea: https://github.com/sclea/far2l-starry-dark-theme
* тема под Dos Navigator от P@V: https://t.me/far2l_ru/38541
* тема от tempergate: https://github.com/elfmz/far2l/discussions/2974
* тема от vitalfadeev: https://github.com/elfmz/far2l/discussions/3305
* тема от voidterm: https://github.com/elfmz/far2l/discussions/3458