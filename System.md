# CKLib UI System Module
## Version 1.004
### Author: Arnaud Cassone © Artcraft Visuals

This is the core System module of the CKLib UI system.
- It manages all modules and provides saving / loading functionalities for the CKUI modules.
- It uses the config.json file to store and retrieve settings.
- It saves and loads module parameters based on user-defined settings.
- It saves a backup of the config file in the backup folder.
- It manages a State Machine to handle different system states.
- It takes changes based on the current project state on the modules.


## Usage
There is two main areas :


<img width="1080" height="512" alt="Debug CKUI" src="https://github.com/user-attachments/assets/6aa7ca55-e45a-45f0-a1f1-c1c6c3f569de" />

* The left part is used to setup the main State Machine logic.
> it remains open on this fixed part of the UI.

* The System tab on the top menu is used to debug realtime CPU / GPU / Memory consumption and states.
> * This allows to monitor the current project performance and states.
> * Must be closed when not used to avoid performance drop.
> * Check the CPU / GPU consumption of each Scenes / TOP / CHOP used in the content manager.

## Troubleshooting
- Ensure to identify the bottlenecks in the State Machine logic.
- Verify for each Module the cooking time and memory usage.


