# External
## Version 1.201
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [External](https://github.com/CraftKontrol/CKUI/wiki/External)

External saves and versions a component as a .tox file, from inside TouchDesigner.
Every CKUI module contains it: it is the **External** page of the module parameters.

Features:
- Save the component to its .tox file
- Increase the version number at each save
- Write the README.md next to the .tox, with the parameter table
- Keep a copy of the previous version
- Show the README descriptions as help on the parameters

## Usage
1. Put the External component inside your component.
2. Set the *External .tox* path of your component (Common page). The README.md is read and written in the same folder.
3. Press **Save** on the External page, or use the save shortcut while you are inside the component.

> * The text above `## Parameters` in the README.md is yours: it is kept at each save.
> * The parameter table is written again at each save.

> note: Save writes everything the component contains. For the Content Manager, this includes the scenes of the current project.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Header|Header| Name and version of the component |
|Author|Header| Author |
|Builtin|Toggle| Show the built-in TouchDesigner parameters |
|Autosave|Toggle| Copy the previous .tox to the Backup folder before saving |
|Save|Pulse| Save the .tox and the README.md |
|Help|Pulse| Open the README |
