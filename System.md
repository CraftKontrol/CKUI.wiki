# CKLib UI System Module
## Version 1.056
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [System](https://github.com/CraftKontrol/CKUI/wiki/System)

This is the core System module of the CKLib UI system.
- It manages all modules and provides saving / loading functionalities for the CKUI modules.
- It uses the config.json file to store and retrieve settings.
- It saves and loads module parameters based on user-defined settings.
- It saves a backup of the config file in the backup folder.
- It manages a State Machine to handle different system states.
- It takes changes based on the current project state on the modules.


## Usage
There is two main areas : The State Machine and the System Tab.
* The System tab on the top menu is used to debug realtime CPU / GPU / Memory consumption and states.
> * This allows to monitor the current project performance and states.
> * Must be closed when not used to avoid performance drop.
> * Check the CPU / GPU consumption of each Scenes / TOP / CHOP used in the content manager.

![image of system overview](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_System_Overview.png)
<br/><br/>

* The left part is used to setup the main State Machine logic.
> it remains open on this fixed part of the UI.

![image of system state machine](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_System_StateMachine.png)
<br/><br/>

It also has a config file area and a help button to open the Wiki.

![image of system FPS monitoring](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_System_FPS.png)
<br/><br/>

> When clicked on the Open Config button, it opens the Config dialog.

## State Machine parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Scene|Menu|The active scene|
|Opennetwork|Pulse|Opens the network of the active scene|
|Transitiontime|Float|Fade between two scenes, in seconds. 0 = no transition. The previous scene stops cooking at the end of the fade|

At startup, System loads the modules set to auto load, opens the outputs that are On, and resets the active scene.

## Startup test
System tests the installation 15 seconds after the start. The test takes 10 seconds and does not stop the show. To run it again, click **Run startup test** at the bottom of the System tab.

| Test | WARNING (orange) | ERROR (red) |
|------|------------------|-------------|
|Screens|No output is On|An output is On, but its monitor is not connected|
|Sensors|A sensor is active, but no device is chosen|An active sensor sends no data|
|Audio||The output device of an active engine is not found|
|Config||`config.json` is missing or cannot be read|
|Frame rate|Less than 95 % of the project frame rate||
|Disk|Less than 10 GB free|Less than 1 GB free|
|Server|CKServer does not answer, the logs stay on the computer||

The result is in the System tab and in the log. A message opens on the screen only if there is an ERROR.

## Logger options
The Performance view of the System tab (bottom right) also shows the main options of the Logger of the Project Manager: **Active**, **Log Level**, **Log to Textport**, **Log to File**, **Log Folder**, **Open Log Folder**, **Open Log File** and **Log to CKServer**. See [Project Manager](https://github.com/CraftKontrol/CKUI/wiki/ProjectManager).

## CKUI bar
At startup, System adds a CKUI bar on the right of the TouchDesigner top bar. Each button opens its place in the network editor under the mouse:
- the first button, in blue, shows the active scene and opens its **Content**,
- then **Scenes**, **Content** (Content Manager), **Rendering**, **Output**, **Sensors**, **Audio**, **System**, **Ui**, **WebLogger** and **Project** (Project Manager).

The bar is installed again at each start. To change the places, edit the table `System/Navigation/places`.

## Bookmarks
At startup, System adds TouchDesigner bookmarks to the main places of CKUI: **CK Scenes**, **CK Content Manager**, **CK Rendering**, **CK Output**, **CK Sensors**, **CK Audio**, **CK System**, **CK Ui**, **CK WebLogger** and **CK Project Manager**.
- Open them with the bookmark icon of a pane bar, or with **Alt+B**. Click one to open its network in the pane.
- They are saved with the project, in `/local/bookmarks`.
- A missing bookmark is added again at the next start, a wrong path is fixed. Your own bookmarks are not changed.

## The Config Dialog
The Config Dialog is used to setup the saving / loading functionalities of the CKUI System modules from the config.json file.
* The config json is located on the root folder of the Touchdesigner project.
* It is automatically created when the Project Manager module is used for the first time.

![image of the config dialog](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_Config_Dialog.png)
<br/><br/>

* The left part is used to manually load a module configuration from the config.json file.
* The right part is used to automatically load a module on startup based on json settings. A module added to the project, or an image effect, appears here too.
* The Save Config button is used to save the current module parameters to the config.json file. It will also create a backup of the config file in the backup folder.

The config.json file structure is the following:
```json
{
    "Project": "project_name",
    "ToolsPath": "path/to/libs",
    "LogPath": "path/to/logs",
    "TouchDesignerVersion": "current_version",
    "CKServer": { "TokenLog": "" },
    "WebLogger": { "Password": "" },
    "Modules": {
        "Output": { "Auto Load": true }
    },
    "Properties": {
        "Output": { "Output0monitor": 1, "Output0open": true }
    }
}
```
- `CKServer`: token of the remote logs, see [Project Manager](https://github.com/CraftKontrol/CKUI/wiki/ProjectManager). Empty = local logs only.
- `WebLogger`: password of the web page, see [WebLogger](https://github.com/CraftKontrol/CKUI/wiki/WebLogger). Empty = no password, and no remote control.

Each module section contains specific parameters that can be saved and loaded automatically. The `Modules` section controls which modules are loaded on startup, while the `Properties` section stores all module-specific settings and parameters.

## Troubleshooting
- Ensure to identify the bottlenecks in the State Machine logic.
- Verify for each Module the cooking time and memory usage.


