# Руссификатор игры Casualties: Unknown и модов к ней.

## Инфоблок

Данный перевод для Casualties: Unknown является неофициальным и поддерживается сугубо на энтузиазме  

**RU-r - голый руссификатор с цветовой индикацией.**

**RU-r_Extended - Ru-r + частичный перевод кооп мода KrokMP.**

**RU-r_Extenden++ - Добавлены тэги для облегчения поиска предметов, работает без установки UniRuPatch но в крафтовом меню имеет лишние пробелы между названием и кол-вом того, сколько будет скрафчено.**

**UniRuPatch - универсальный руссификатор для работы в паре с Ru-r_Extended++. Фиксит пробел который появляется из-за тэгов. Фиксит проблему отображения рецептов - когда не отображаются все необходимые для крафта ингридиенты. И переводит часть модов. Полный список в конце README.**

**Особенности руссификаторов**

   - Полный перевод доступного текста в игре "Ru-r, Ru-r_Extended"

   - Частичная поддержка мода KrokMP "Ru-r_Extended" (Временно не поддерживается) 

   - Цветовая индикация внутри текста для быстрого поиска информации. "Ru-r, Ru-r_Extended"

<img width="499" height="171" alt="CU" src="https://github.com/user-attachments/assets/fd51c18d-f6ca-45ae-bb0e-07a283bbd429" />

**Для игры с руссификатором на старых версиях есть возможность получить файл локализации со страницы релизов**

**На данный момент руссификатор по прежнему поддерживается хоть и только основной перевод RU-r**

## Установка

1. Скачать руссификатор который вам по душе, разница о них чуть выше

Скачать можно:
     
   -  [Со страницы "Releases"](https://github.com/Pirozechnik/scavgame-locale-RU-r/releases) \*рекомендуется\*

<img width="1490" height="550" alt="image" src="https://github.com/user-attachments/assets/aeea2e57-d38d-4615-a60a-4d53039cf7f0" />

   - Скачать файл с репозитория кнопкой "Download raw file" при выборе файла, выше.

<img width="1446" height="203" alt="image" src="https://github.com/user-attachments/assets/5f88fe63-eb09-4755-b4b9-ff7107a2b03d" />

2. Перейди в папку с игрой "Casualties: Unknown"

    Для стима: Библиотека > Выбрать игру "Casualties: Unknown" > Нажать на значок шестерёнки справа > Управление > Посмотреть локальные файлы

<img width="492" height="443" alt="steam" src="https://github.com/user-attachments/assets/a75ee168-9c82-4c62-8739-3c365b35db21" />

3. Поместить один из файлов "RU-r.json, RU-r_Extended.json" по пути *"Папка с игрой\CasualtiesUnknown_Data\Lang"*, рядом с файлом "EN.json"

<img width="638" height="130" alt="image" src="https://github.com/user-attachments/assets/fa1208a0-95d4-4a3c-99e7-4754d5a029e4" />

5. Зайти в игру > Перейти в настройки (синяя капсула слева) > Language > Выбрать необходимый файл локализации.

   Примечание: Если навести курсор на руссификатор, можно посмотреть информацию о нём.

6. Вы прекрасны!

   Инструкция установки UnRuPatch ниже.
      
## Блок ссылок

   - [Мод UniRuPatch](https://www.nexusmods.com/scavprototype/mods/375), информация о нём изложена ниже.

   - [Telegram-канал с информацией об обновлениях](https://t.me/C_U_RU_r)
   
   - [Telegram-чат](https://t.me/+9swmn_fU8QYwYzZi), то же самое но можно:
   
      -Почитать как я сру мыслями по поводу всяких вещей которые можно сделать для руссификации
   
      -Пингануть меня чтобы я что либо исправил/добавил/рассказал что сейчас в работе
   
      -Написать что мой перевод невероятной паршивости
 
<img width="200" height="238" alt="image" src="https://github.com/user-attachments/assets/5badd4cf-d585-4f3d-a1f0-ad6f10ec14d3" />


# Мод UniRuPatch

## Что это такое? 

Модификация призваная расширить возможность перевода модов на русский (или любой другой язык, по этому и "Uni" - "Universal")

## Установка мода

1. Иметь установленный [BepInEx](https://github.com/bepinex/bepinex), он и даёт модам работать.

2. Скачать архив UniRuPatch.zip [со страницы релизов](https://github.com/Pirozechnik/scavgame-locale-RU-r/releases) или с [NexusMods](https://www.nexusmods.com/scavprototype/mods/375)

3. Распаковать содержимое архива в корень игры

4. Выбрать в настройках языка "Русский Extended++"

5. Вы ещё более прекрасны чем раньше!

## FAQ

**В чём разница между файлами "Ru-r" и "Ru-r_Extended?:** В Extended частично добавлены переводы некоторых модов. "Частично" только по тому что не все моды использую ключи которые можно свободно изменять.

**Сломается ли что либо если я поставлю "Ru-r_Extended" без модов?:** Нет, строчки будут лежать мёртвым грузом ожидая подключения соответствующего мода, не влияя на игру в противоположном случае. 

**Зачем нужно тогда 2 разных файла?:** Потому что гладиолус. 

**Теперь появился ещё и RU-r_Extended++, он то зачем нужен?:** Имеет костыльную систему тегов. Необходим для работы UniRuPatch. 

## Список поддерживаемых модов

KrokoshaMP mod v4.0.1 ( Casualties Together )

Prosthetics v0.8.9

QoL Unknown v1.0.4.6

Auto's Arsenal

Bomber Strike

Hard mode

CatPatch

Cigarrets

Cu-Hotbar

Dog things

Escape From Casualties

Galaxy Gray Technology Company

Gunsaw Genetics

Maid dress

Maxwell Cat Companion. Multiplayer Compatable (Casualties Things)

MoreWatchInfo

NewClothing

NewFirearms

New Gun

MULTIPLAYER_Sprite_Player_Customizer_ MULTIPLAYER

Re-Growth Serums

Starter Game Modifiers (SGM)

Weight Metal




