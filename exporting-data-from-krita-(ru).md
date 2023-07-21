# Заметки об экспорте данных из Krita

[![en](https://img.shields.io/badge/lang-en-red.svg)](exporting-data-from-krita-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](exporting-data-from-krita-(ru))

<p align="center"><img src="https://github.com/nklbdev/godot-4-importality/assets/7024016/0f90ca61-0b49-4879-a733-e0e1df68c443" /></p>

[Krita](https://krita.org) - это мощное приложение для рисования растровой графики и анимации, ретуши и различных преобразований изображений. Так же у него есть некоторые функции векторной графики. Оно построено на базе [фреймворка Qt](https://www.qt.io/) и является частью [KDE](https://kde.org/). Оно поддерживает установку различных плагинов и ресурсов, таких как кисти и эффекты. У него есть [API](https://api.kde.org/krita/html) для сценариев на [Python](https://www.python.org/) и небольшой [CLI](https://docs.krita.org/en/reference_manual/linux_command_line.html) (интерфейс командной строки) для экспорта или преобразования файлов.

Для работы с анимацией в Krita есть докеры (паркующиеся окна):

- [Animation Timeline](https://docs.krita.org/en/reference_manual/dockers/animation_timeline.html), на котором расположена таблица слоёв и ключевых кадров и органы управления воспроизведением;
- [Storyboard](https://docs.krita.org/en/reference_manual/dockers/storyboard_docker.html), на котором можно выделить несколько диапазонов времени для разных анимаций;
- [Onion Skins](https://docs.krita.org/en/reference_manual/dockers/onion_skin.html), так называемая "луковая шелуха", на котором можно задать степень видимости предыдущих и последующих кадров для облегчения рисования движений

Выбор диапазона кадров для воспроизведения сделан не самым удобным образом: для этого нужно нажать кнопку меню настроек анимации (Animation settings menu) и явно указать номера начального и конечного кадров. Для облегчения этого выбора я сделал специальный плагин [Storyboard timeline selector](https://github.com/nklbdev/krita-storyboard-timeline-selectior), который автоматически выбирает кадры, входящие в историю при нажатии на неё левой кнопкой мыши.

<p align="center"><img src="https://github.com/nklbdev/godot-4-importality/assets/7024016/fed9f817-60c5-4de6-bc84-912cbdc997d3" /></p>

Krita сохраняет свои проекты в файлах с расширением `*.kra`. Это обычные ZIP-архивы, в которых находятся метаданные в виде XML-файлов и растровые данные в виде PNG-файлов. Так же в них есть PNG-файл миниатюры с именем `preview.png` и файл с полноразмерным сведённым изображением с именем `mergedimage.png`. Таким образом для импорта `.kra`-файла в движок Godot в виде обычного изображения не нужно никаких дополнительных инструментов. Плагину достаточно открыть архив и извлечь из него файл `mergedimage.png`. Но с экспортом последовательности кадров всё обстоит сложнее.

Во-первых, для экспорта последоваетельности кадров не удастся обойтись без самой Krita, потому что только она может правильно свести все данные, хранящиеся в файле и применить к результатам разные преобразования и эффекты. Во-вторых, невозможно запустить второй экземпляр Krita в то время, как первый уже запущен.

Krita в монопольном режиме использует базу данных [SQLite](https://www.sqlite.org) для работы со своими ресурсами в своей папке в профиле текущего пользователя. Krita позволяет создать несколько окон, но они все управляются одним и тем же экземпляром приложения. По этому консольная команда Krita на экспорт кадров заблокируется в ожидании, пока не будут закрыты все окна Krita.

Но что же делать, если вы нарисовали еще несколько кадров, сохранили файл, и переключаетесь в окно Godot, чтобы сразу увидеть обновлённый ресурс? Импорт зависнет до тех пор, пока вы не закроете Krita! К счастью, выход есть, хоть он и не самый удобный: сделать так, чтобы Godot запускал команду Krita от имени другого пользователя. Для этого в разных операционных системах есть разные инструменты:

Windows:

- [runas](https://en.wikipedia.org/wiki/Runas) от [Microsoft](https://www.microsoft.com)
- [Start-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process) от [Microsoft](https://www.microsoft.com) - командлет среды [PowerShell](https://learn.microsoft.com/en-us/powershell)
- [PsExec](https://learn.microsoft.com/ru-ru/sysinternals/downloads/psexec) от [Mark Russinovich](https://en.wikipedia.org/wiki/Mark_Russinovich)
- [gsudo](https://github.com/gerardog/gsudo) от [Gerardo Grignoli](https://github.com/gerardog)
- [MiniRunAs](https://www.source-code.biz/snippets/c/1.htm) от [Christian d'Heureuse](https://www.inventec.ch/chdh)
- [runAs](https://github.com/JetBrains/runAs) от [JetBrains](https://www.jetbrains.com)
- ... и множество других

Linux:

- [runuser]()
- [su](https://ss64.com/bash/su.html) - substitute user (подмена пользователя)
- [sudo](https://ss64.com/bash/sudo.html) - super user do (выполняется суперпользователем)
- [chpst](http://smarden.org/runit/chpst.8.html) - changed process state (запуск приложения с изменённым состоянием процесса)

Mac OS:

- [su](https://ss64.com/osx/su.html)
- [sudo](https://ss64.com/osx/sudo.html)

Создайте в своей операционной системе специальную учётную запись для запуска Krita. Теперь у вас будет 2 варианта работы:

- Запускать Krita для рисования от имени дополнительного пользователя, а в Godot работать от имени основного. Тогда для экспорта плагин будет запускать команду Krita от имени основного пользователя (наиболее простой вариант, но Krita будет сохранять данные своих сессий в профиле дополнительного пользователя).
- Запускать Krita и Godot из-под основного пользователя, но создать специальную команду или сценарий оболочки командной строки, который будет запускать Krita для экспорта из-под дополнительного пользователя (более сложный и более опасный вариант, потому что возможно вам придется в файле сценария указать пароль для дополнительного пользователя).

[Скрипт PowerShell для запуска команды от имени другого пользователя с сохранёнными учётными данными](https://gist.github.com/nklbdev/96ba2b7217c7665d7eb2fa99cca8f480)


<p align="center"><img src="https://github.com/nklbdev/godot-4-importality/assets/7024016/00c5c63b-0987-4e5a-b1ed-eca5d3d5e9b7" /></p>