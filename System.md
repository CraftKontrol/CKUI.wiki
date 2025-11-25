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
There is two main areas : The State Machine and the System Tab.


<img width="971" height="543" alt="image" src="https://github.com/user-attachments/assets/9690cb48-1922-483a-ae4e-e74011bab101" />


* The left part is used to setup the main State Machine logic.
> it remains open on this fixed part of the UI.

<img width="208" height="914" alt="image" src="https://github.com/user-attachments/assets/b1945e91-470d-4ab1-96a2-6573aa5644f9" />


* The System tab on the top menu is used to debug realtime CPU / GPU / Memory consumption and states.
> * This allows to monitor the current project performance and states.
> * Must be closed when not used to avoid performance drop.
> * Check the CPU / GPU consumption of each Scenes / TOP / CHOP used in the content manager.

## Troubleshooting
- Ensure to identify the bottlenecks in the State Machine logic.
- Verify for each Module the cooking time and memory usage.


