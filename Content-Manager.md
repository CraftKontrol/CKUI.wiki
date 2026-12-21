# CKLib UI Content Manager Module
## Version 1.058
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Content Manager](https://github.com/CraftKontrol/CKUI/wiki/Content-Manager)

This module is used in the CKLib UI system to manage content elements.
It provides functionality to cook scenes dynamically with cooking optimizations.
Only the active scene cooks, and it is reset each time it becomes active.

## Scenes
- Template: [copy it](https://github.com/CraftKontrol/CKUI/wiki/Create-a-scene) to create a scene. It is the only scene saved in the .tox. The link of the copy to Template.tox is turned off automatically.
- Analysis scenes: added by the Sensors module, one for each sensor of the project.

## Save
the scenes of the project stay in the project, but they are not in the .tox. A message gives their names. The .tox is ready after about 10 seconds, when this message opens.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Scene|Menu|The active scene. Only this scene and the previous one (during the transition) cook, all the others are stopped|