# About importing data from Aseprite/LibreSprite

[![en](https://img.shields.io/badge/lang-en-red.svg)](exporting-data-from-aseprite-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](exporting-data-from-aseprite-(ru))

<p align="center">
<img alt="Aseprite logo" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/e462aa03-3895-4c32-8b4a-294099b9c5e9" />
</p>

[Aseprite](https://www.aseprite.org) is a wonderful application for working with pixel-art graphics and animation. It has many handy drawing tools, the ability to change palettes and a table of layers and frames. On the frame line, you can highlight ranges using tags, in which you can specify the direction and number of repetitions of the animation. For each frame, you can individually set the duration. Layers can be of 4 types: regular raster layer, reference layer, tile map layer and layer group.

It has a simpler but free counterpart - [LibreSprite](https://libresprite.github.io/). It has been founded by a group of independent developers since Aseprite changed its license and ceased to be free software, although it remained in the status of open source software. LibreSprite has been forked from the latest Aseprite commit released under a free software license.

LibreSprite has a lot less features but can replace Aseprite for Importality. But with some restrictions. For example:

- It doesn't recognize "ping-pong reversed" animation direction. It will do "forward" instead.
- It does not recognize the number of repetitions of the animation. Instead, all animations will be infinite.
- It may not recognize many of the new features that Aseprite has introduced since then, such as tilemaps. It can also have problems with layer groups, as it only supports individual layers.

The direction of the animation and the number of repetitions can be overriden using suffixes in the tag names:

```
<animation_name> [-d:<direction>] [-r:<repeat_count>]
```

Where:
- `direction` - animation direction. Possible values:
     - `f` (forward)
     - `r` (reverse)
     - `pp` (ping-pong)
     - `ppr` (ping-pong reverse)
- `repeat_count` - the number of repetitions of the animation (default 1). If set to 0, the animation will loop indefinitely

For example:

```
Idle -r:0
Walk -r:0
Jump -r:1
Crouch -r:1
Hurt -r:1
Die -r:1
Special -d:pp -r:0
```

<p align="center">
<img src="https://github.com/nklbdev/godot-4-importality/assets/7024016/d09a9a3f-915c-4281-bf83-120bf203789e" />
</p>

Aseprite allows you to flexibly configure export to different formats, specify which layers and tags will be involved in the export, and most importantly, create animation atlases, the so-called sprite sheets. It also has a rich [API](https://www.aseprite.org/docs/scripting) for [Lua](https://www.lua.org) and [CLI](https://www.aseprite.org/docs/cli/) (command line interface).

<p align="center">
<img src="https://github.com/nklbdev/godot-4-importality/assets/7024016/7ec826f4-3406-4e04-ac6f-4c679d427ed5" />
</p>

In order not to have to manually call the export from Aseprite/LibreSprite manually and then configure the import of its results into the Godot project, you can configure the import of `*.aseprite` files using Importality. To do this, in the editor settings in the "Importality" section [specify the temporary files directory](about-temporary-files-and-ram_drives-(en)) and specify the path to the Aseprite (or LibreSprite) executable file (Aseprite/LibreSprite). Then select the `*.aseprite` file in the Godot file system tree, select the required import format in the "Import" tab, configure its parameters and click the "Reimport" button. If you change the import format, the engine may require a restart.

<p align="center">
<img src="https://github.com/nklbdev/godot-4-importality/assets/7024016/641a66f4-452d-4cf2-8d2e-1c681a62c6a6" />
</p>

If you import a `*.aseprite` file as an image, only the first frame of the image will be imported. If you import it as a set of animations, then one animation will be created for each tag on the frame table. The plugin recognizes the direction of the animation and the number of iterations.

<p align="center">
<img alt="Settings" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/9a88f527-89ce-4692-91aa-d3ce7a41ba5b" />
</p>
<p align="center">
<img alt="Import options" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/139c9f0a-7cd8-492d-834e-46306d4241ea" />
</p>

## Split layers

By default, Importality composites all visible layers into a single sprite per frame. Enabling the **Split layers** import option creates a separate set of animations for each visible pixel layer. The resulting animation names follow the pattern:

```
<layer_name>/<tag_name>
```

This is useful when you have several character animations drawn on different layers simultaneously so that you can see them all at once in the editor.

## Per-layer canvas offset

When working with split layers, each layer may be drawn at a different position on the canvas so that several animations are visible at the same time in Aseprite. To correctly position sprites after import, you can specify a per-layer canvas offset using the `-o:x,y` parameter. The offset shifts the layer content so that the point `(x, y)` on the canvas becomes the origin `(0, 0)` in the exported sprite.

You can specify the offset in two ways — the layer name takes priority over user data:

**In the layer name:**
```
My Layer -o:64,0
```

**In the layer User Data field** (set via Layer → Properties → User data):
```
-o:64,0
```

Both `x` and `y` may be negative. Pixels outside the canvas bounds after the shift are clipped automatically.

If there are any errors during the import, carefully read the messages in the "Output" console and check if the paths in the addon settings (in the editor settings) and the import parameters are filled in correctly. Removing the `*.import` file next to the `*.aseprite` file and files of the same name from the hidden `.godot/imported` folder can also help. If these steps don't help, [create an issue](https://github.com/nklbdev/godot-4-importality/issues) about your problem in this repository, and describe your problem there. Specify in it your operating system, version of Aseprite, its distribution method and version of the Godot engine. Attach screenshots and other materials that will help you reproduce and fix your problem. You will greatly help this development of the project!
