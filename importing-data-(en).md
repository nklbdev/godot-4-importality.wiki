# About importing data into Godot resources

[![en](https://img.shields.io/badge/lang-en-red.svg)](importing-data-(en))
[![ru](https://img.shields.io/badge/lang-ru-green.svg)](importing-data-(ru))

## RESET animation

For resources that use `AnimationPlayer` (Sprite2D with AnimationPlayer, Sprite3D with AnimationPlayer, TextureRect with AnimationPlayer) as well as `SpriteFrames` (AnimatedSprite2D, AnimatedSprite3D), Importality can optionally create a special animation named **RESET**.

This animation contains a single keyframe at time 0 that sets the node to display the very first frame of the first imported animation. Godot uses the RESET animation to restore a node to its default visual state when no other animation is playing — which prevents the node from showing a stale frame from whatever animation ran last.

Enable the **Create RESET animation** import option to have Importality generate this animation automatically. It is skipped if you have already defined an animation named RESET yourself.
