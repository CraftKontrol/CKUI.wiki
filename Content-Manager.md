# CKLib UI Content Manager Module
## Version 1.055
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Content Manager](https://github.com/CraftKontrol/CKUI/wiki/Content-Manager)

This module is used in the CKLib UI system to manage content elements.
It provides functionality to cook scenes dynamically with cooking optimizations.
It looks inside the scene for specific tagged nodes to control their active state and reset them when the scene is launched.
It also manage textures GPU memory by reducing the resolution to 1x1 when not active.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Scene|Menu|The active scene. Only this scene and the previous one (during the transition) cook, all the others are stopped|