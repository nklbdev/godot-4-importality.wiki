# Заметки об экспорте данных из Pixelorama

[![en](https://img.shields.io/badge/lang-en-red.svg)](exporting-data-from-pixelorama-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](exporting-data-from-pixelorama-(ru))

<p align="center">
<img alt="Logo" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/2d6a304f-b342-4926-9ec1-a5140651339a" />
</p>

[Pixelorama](https://orama-interactive.itch.io/pixelorama) - это pixel-art редактор, построенный на базе движка Godot. Отличный пример того, что Godot может использоваться не только как игровой движок, но и как средство разработки настольных приложений. Это программное обеспечение с открытым исходным кодом, распространяется по лицензии MIT. Репозиторий находится на [GitHub](https://github.com/Orama-Interactive/Pixelorama).

Pixelorama из коробки позволяет использовать:

- Слои
- Шкалу кадров
- Тэги на шкале кадров, обозначающие участки отдельных анимаций
- Редактируемые палитры
- Инструменты, назначаемые на левую и правую кнопки мыши
- И многое другое

<p align="center">
<img alt="Screenshot" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/408ac37b-2671-4a51-b082-9f4dbc9837af" />
</p>

Для экспорта серии анимаций из документа Pixelorama (`*.pxo`) используются тэги шкалы кадров Pixelorama. К сожалению, в них нельзя отдельно указать направление проигрывания и количество повторов анимации. По этому для указания этих параметров используйте суффиксы, добавляемые в конце имени тэга:

```
<animation_name> [-d:<direction>] [-r:<repeat_count>]
```

Где:
- `direction` - направление анимации. Возможные значения:
    - `f` (forward) - вперёд (по умолчанию)
    - `r` (reverse) - обратно
    - `pp` (ping-pong) - вперёд, а затем обратно
    - `ppr` (ping-pong reverse) - сначала обратно, а затем вперёд
- `repeat_count` - количество повторений анимации (по умолчанию 1). Если указано 0, анимация будет зациклена бесконечно.

Например:

```
Idle -r:0
Run -r:0
Jump
Crouch
Hurt
Die
Special -d:pp -r:0
```

<p align="center">
<img alt="Screenshot" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/dd8bd32a-a714-40dd-9674-b9b0f261e54c" />
</p>

