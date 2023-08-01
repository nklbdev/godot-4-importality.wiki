# About importing data from Piskel

[![en](https://img.shields.io/badge/lang-en-red.svg)](exporting-data-from-piskel-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](exporting-data-from-piskel-(ru))

<p align="center">
<img alt="Logo" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/0f236919-4549-4442-b39c-5fb3ecb02c05" />
</p>

[Piskel](https://www.piskelapp.com) is a very simple pixel art editor written in JavaScript that works [in a browser window](https://www.piskelapp.com/p/create/ sprite) and as a standalone application.

<p-align="center">
<img alt="Interface" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/f00e86fe-1ea2-4dce-abdd-9ea7e3c70c1d" />
</p>

## Piskel's problems

### No way to specify multiple animations on a framebar

To export a Piskel document into a series of animations, Godot's Import Options window has an option called "Piskel -> Animations Parameters", which is an array of strings.

Each row in the array represents an animation that will be exported from the document. Enter the following format strings into this array:

```
<animation_name> -f:<frames_count> [-d:<direction>] [-r:<repeat_count>]
```

Where:
- `frames_count` - number of animation frames - integer greater than zero
- `repeat_count` - the number of repetitions of the animation (default 1). If set to 0, the animation will loop indefinitely
- `direction` - animation direction. Possible values:
     - `f` (forward) - forward (default)
     - `r` (reverse) - back
     - `pp` (ping-pong) - forward and then back
     - `ppr` (ping-pong reverse) - first back and then forward

For example:

```
Idle -f:4 -r:0
Walk -f:8 -r:0
Jump -f:2 -r:1
Crouch -f:2 -r:1
Hurt -f:2 -r:1
Die -f:8 -r:1
Special -f:6 -d:pp -r:0
```

### It is not possible to specify the range of frames to play

At all.
