# CKLib UI System Module
## Version 1.043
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

## The Config Dialog
The Config Dialog is used to setup the saving / loading functionalities of the CKUI System modules from the config.json file.
* The config json is located on the root folder of the Touchdesigner project.
* It is automatically created when the Project Manager module is used for the first time.

![image of the config dialog](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_Config_Dialog.png)
<br/><br/>

* The left part is used to manually load a module configuration from the config.json file.
* The right part is used to automatically load a module on startup based on json settings.
* The Save Config button is used to save the current module parameters to the config.json file. It will also create a backup of the config file in the backup folder.

The config.json file structure is the following:
```json
{
    "Project": "project_name",
    "ToolsPath": "path/to/libs",
    "LogPath": "path/to/logs",
    "TouchDesignerVersion": "current_version",
    "Modules": {
        "System": {
            "Auto Load": true
        },
        // Other modules...
    },
    "Properties": {
        "System": {
            "parameter": value,
            // Other System module settings
        },
        // Other modules...
    }
}
```

Each module section contains specific parameters that can be saved and loaded automatically. The `Modules` section controls which modules are loaded on startup, while the `Properties` section stores all module-specific settings and parameters.

## Troubleshooting
- Ensure to identify the bottlenecks in the State Machine logic.
- Verify for each Module the cooking time and memory usage.


