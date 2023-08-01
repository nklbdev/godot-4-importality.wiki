# About importing data from Aseprite

[![en](https://img.shields.io/badge/lang-en-red.svg)](exporting-data-from-aseprite-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](exporting-data-from-aseprite-(ru))

<p align="center">
<img alt="Aseprite logo" src="https://github.com/nklbdev/godot-4-importality/assets/7024016/e462aa03-3895-4c32-8b4a-294099b9c5e9" />
</p>

[Aseprite](https://www.aseprite.org) is a wonderful application for working with pixel-art graphics and animation. It has many handy drawing tools, the ability to change palettes and a table of layers and frames. On the frame line, you can highlight ranges using tags, in which you can specify the direction and number of repetitions of the animation. For each frame, you can individually set the duration. Layers can be of 4 types: regular raster layer, reference layer, tile map layer and layer group.

<p align="center">
<img src="https://github.com/nklbdev/godot-4-importality/assets/7024016/d09a9a3f-915c-4281-bf83-120bf203789e" />
</p>

Aseprite allows you to flexibly configure export to different formats, specify which layers and tags will be involved in the export, and most importantly, create animation atlases, the so-called sprite sheets. It also has a rich [API](https://www.aseprite.org/docs/scripting) for [Lua](https://www.lua.org) and [CLI](https://www.aseprite.org/docs/cli/) (command line interface).

<p align="center">
<img src="https://github.com/nklbdev/godot-4-importality/assets/7024016/7ec826f4-3406-4e04-ac6f-4c679d427ed5" />
</p>

In order not to have to manually call the export from Aseprite manually and then configure the import of its results into the Godot project, you can configure the import of `*.aseprite` files using Importality. To do this, in the project settings in the "Importality" section [specify the temporary files directory](about-temporary-files-and-ram_drives-(en)) and specify the path to the Aseprite executable. Then select the `*.aseprite` file in the Godot file system tree, select the required import format in the "Import" tab, configure its parameters and click the "Reimport" button. If you change the import format, the engine may require a restart.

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

If there are any errors during the import, carefully read the messages in the "Output" console and check if the paths in the addon settings (in the project settings) and the import parameters are filled in correctly. Removing the `*.import` file next to the `*.aseprite` file and files of the same name from the hidden `.godot/imported` folder can also help. If these steps don't help, [create an issue](https://github.com/nklbdev/godot-4-importality/issues) about your problem in this repository, and describe your problem there. Specify in it your operating system, version of Aseprite, its distribution method and version of the Godot engine. Attach screenshots and other materials that will help you reproduce and fix your problem. You will greatly help this development of the project!

## Known Issues

### [#1 Aseprite sometimes incorrectly handles paddings between sprites when packing sprite sheets](https://github.com/nklbdev/godot-4-importality/issues/1)

Aseprite sometimes has bugs when packing the sprite sheete, related to spacings between the sprites and the edges of the atlas.

For example, a free set of template animations by the author [Zeggy](https://zegley.itch.io), which can be downloaded from [itch.io](https://zegley.itch.io/2d-platformermetroidvania-asset-pack), Aseprite packs the sprite sheet incorrectly if you specify options:

- Sheet Type: Packed
- Trim Cels: True
- Border Padding: 1
- Spacing (Shape Padding): 1

![image](https://github.com/nklbdev/godot-4-importality/assets/7024016/927c22fd-7523-4590-bcfd-b44a037ef449)

In the picture below, I filled the entire area not used by the sprites with blue, and the places where the sprites are in contact with each other and with the borders of the atlas became visible.

Due to this error, in the near future I will transfer the sprite sheet packing from the Aseprite functionality to my own algorithm, which is used to pack sprite sheets in integrations with other applications.

![ASEPRITE_BUG](https://github.com/nklbdev/godot-4-importality/assets/7024016/a8de8240-1db4-425c-b269-75f6506cd23a)