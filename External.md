# External
## Version 1.203
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [External](https://github.com/CraftKontrol/CKUI/wiki/External)

External saves and versions a component as a .tox file, from inside TouchDesigner.
It works with any component. Every CKUI module contains it: it is the **External** page of the module parameters.

Features:
- Save the component to its .tox file
- Increase the version number at each save
- Write the README.md next to the .tox, with the parameter table
- Keep a copy of each previous version
- Show the README descriptions as help on the parameters

## Usage
1. Put the External component inside your component.
2. Set the *External .tox* path of your component (Common page). The README.md is read and written in the same folder.
3. Press **Save** on the External page, or use Ctrl+Alt+S while you are inside the component. Only the closest component that contains an External is saved, not its parents.

> * The text above `## Parameters` in the README.md is yours: it is kept at each save.
> * The parameter table is written again at each save.

## Version number
The README, the *Header* parameter and the .tox always have the same version number, with 3 decimals.
Each Save reads the README from disk again and adds 0.001. The README needs a line like this one:
```
## Version 1.000
```

## Run code after a Save
If the component has a promoted extension with a function `OnSaved(toxPath)`, it is called after each Save.
Use it for the work that only concerns this component:
```python
def OnSaved(self, toxPath):
	print('Saved in', toxPath)
```

## Troubleshooting
Save stops without writing the .tox, and the Logger gives the reason:
- **Folder not found:** check the *External .tox* path of the component.
- **No line "## Version 1.000":** add this line to the README.md.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Header|Header| Name and version of the component |
|Author|Header| Author |
|Builtin|Toggle| Show the built-in TouchDesigner parameters |
|Autosave|Toggle| Copy the previous .tox to the Backup folder before saving |
|Save|Pulse| Save the .tox and the README.md |
|Help|Pulse| Open the README |
