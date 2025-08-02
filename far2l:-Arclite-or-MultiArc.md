<sup>_Arclite в far2l добавлен в экспериментальном режиме. Замеченные баги просьба сообщать в https://github.com/elfmz/far2l/issues или в телеграм-чате ![изображение](https://github.com/user-attachments/assets/d5de8cb4-3693-4aaf-85a0-015be5062407) https://t.me/far2l_ru_</sup>

# Плагин Arclite в far2l

Arclite добавлен в far2l, начиная с сборки [3b60489](https://github.com/elfmz/far2l/commit/3b6048914bd025a61b24cf6ed237f0e0da2e364c) от 22.07.2025.

⚠️ На **экспериментальный тестовый период** Arclite требует **ручного включения**:

<img width="198" height="184" alt="изображение" src="https://github.com/user-attachments/assets/2d75e22a-b102-42d5-adf5-88764d05740b" />

* F9 → Options → Plugins configuration (Alt+Shift+F9) → Выбрать ArcLite → Поставить галочку `[x] Enable Arclite plugin`
* или в ~/.config/far2l/plugins/arclite/arclite.ini прописать `plugin_enabled=1`.

## Предпочтения между плагинами, выполняющими одинаковые действия
* Рекомендуется значение `[?]` или `[ ]` опции `File processing (OpenFilePlugin)` (из диалога F9 → Options → "Plugins manager settings"), тогда плагины обрабатываются внутри far2l по алфавиту, соответственно Arclite гарантированно получает управление первым, а что он не умеет, то это дойдёт далее стандартным образом в MultiArc ([пояснение](https://github.com/elfmz/far2l/pull/2670#issuecomment-2664040997)).
* При значении `[?]` при выборе действий обрабатываемых обоими плагинами (например, по **Shift**+**F1** или **Shift**+**F2**) будет предложен плагин на выбор <img width="143" height="57" alt="изображение" src="https://github.com/user-attachments/assets/cf9f9bd1-6a30-4dcb-9ae5-18ec5f56d8b0" />, а при пустом `[ ]` сразу перехватится первым из плагинов.

## Что такое Arclite
Arclite — ещё один **плагин для работы с архивами**; альтернатива MultiArc (есть функции, которые поддерживает только MultiArc, и наоборот) с продвинутой обработкой некоторых форматов архивов (7z, zip, tar, ...):

* требует наличия в системе совместимого `7z.so`;
* для **понимаемых форматов** сразу **работа с файлами самостоятельно** без вызова внешних консольных утилит;
* **многопоточность** при обработке архивов;
* **прогресс бар** при упаковке-распаковке;
* упаковка-распаковка **нескольких файлов в один заход**, а не по очереди каждый;
* запакованные с паролем (в том числе с **зашифрованным оглавлением**) архивы понимает и обрабатывает.

## Известные особенности Arclite и их решения
* В настройках F9 → Options → Plugins configuration (Alt+Shift+F9) → ArcLite обратите внимание на галочку `[x] Use own panel view mode` — возможно Вам комфортнее её снять, чтобы наследовать режимы панелей.
* При упаковке в **tar** ошибка <img width="250" height="77" alt="изображение" src="https://github.com/user-attachments/assets/a395b131-3e7c-4810-ac99-797d03a66179" />
    - решение: такое возникает при работе с старой `7z.so` из p7zip — попробуйте выбрать **Method** — **Default**.
* В F9 → Options → Plugins configuration (Alt+Shift+F9) → ArcLite → **7z library info** версии используемых динамических библиотек показываются как 0.0.0.0:
    - объяснение: это признак работы с старой `7z.so` из p7zip.
* Распаковка с сохранением у файлов **прав** и **владельца/группы**:
    - решение: не забывайте при распаковке выставлять нужные галочки <img width="291" height="155" alt="изображение" src="https://github.com/user-attachments/assets/91a6dc8d-87e4-4ce5-b379-93ad06f5f7c2" />

## Известные проблемы Arclite
* Не работает **эскалация привелегий** <img width="278" height="83" alt="изображение" src="https://github.com/user-attachments/assets/893d1990-f183-48d0-b36d-10d104e6c3a5" />
    - решение: следите за [#2812](https://github.com/elfmz/far2l/issues/2812)

* ⚠️⛔️ При сборке arclite с включенной
[<img width="16" height="13" alt="image" src="https://github.com/user-attachments/assets/6eba92cb-a566-4b7c-b925-c59d72e3a0c4" /> LTO-оптимизацией](https://en.wikipedia.org/wiki/Interprocedural_optimization) `-DCMAKE_CXX_FLAGS="-flto=auto -ffat-lto-objects"` <sub>(так собирается в [ppa](./#ppa) и в некоторых дистрибутивах)</sub> упаковка файлов (не каталогов) в архив может приводить к быстрому выжиранию ресурсов вплоть до **подвисания системы**, требующему **хард ресет**:
    - решение: следите за [#2814](https://github.com/elfmz/far2l/issues/2814)

* в [портативной версии far2l](./#portables) arclite автоматически не подхватывает внешние библиотеки 7z.so из системы
