# Заметки об экспорте данных из Piskel

[![en](https://img.shields.io/badge/lang-en-red.svg)](exporting-data-from-piskel-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](exporting-data-from-piskel-(ru))

<p align="center">
<img alt="Logo" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/0f236919-4549-4442-b39c-5fb3ecb02c05" />
</p>

[Piskel](https://www.piskelapp.com) - это очень простой pixel-art редактор, написанный на JavaScript, и работающий как [в окне браузера](https://www.piskelapp.com/p/create/sprite), так и в виде отдельного приложения.

<p align="center">
<img alt="Interface" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/f00e86fe-1ea2-4dce-abdd-9ea7e3c70c1d" />
</p>

## Проблемы Piskel

### Нет возможности указать несколько анимаций на общей шкале кадров

Чтобы экспортировать документ Piskel в серию анимаций, в окне опций импорта Godot есть опция "Piskel -> Animations Parameters", которая представляет из себя массив строк.

Каждая строка в массиве представляет анимацию, которая будет экспортирована из документа. Введите в этот массив строки следующего формата:

```
<animation_name> -f:<frames_count> [-d:<direction>] [-r:<repeat_count>]
```

Где:
- `frames_count` - количество кадров анимации - целое число больше нуля
- `repeat_count` - количество повторений анимации (по умолчанию 1). Если указано 0, анимация будет зациклена бесконечно
- `direction` - направление анимации. Возможные значения:
    - `f` (forward) - вперёд (по умолчанию)
    - `r` (reverse) - обратно
    - `pp` (ping-pong) - вперёд, а затем обратно
    - `ppr` (ping-pong reverse) - сначала обратно, а затем вперёд

Например:

```
Idle -f:4 -r:0
Walk -f:8 -r:0
Jump -f:2 -r:1
Crouch -f:2 -r:1
Hurt -f:2 -r:1
Die -f:8 -r:1
Special -f:6 -d:pp -r:0
```

### Нет возможности указать диапазон кадров для проигрывания

Совсем.
