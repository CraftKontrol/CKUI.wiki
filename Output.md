# CKLib UI Output Module
## Version 1.017
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Output](https://github.com/CraftKontrol/CKUI/wiki/Output)

This module is used in the CKLib UI system to handle output settings.
It allows to manage multiple output windows with different resolutions and settings.
It Connects directly to the CKLib UI system for seamless integration.

#### Usage
1. Ensure the topselect parameter is set to the desired TOP for output.
2. Configure the resolution, monitor, and other settings for each output window as needed.
3. Press the Open toggle to activate the output window.

![video of output monitor projector](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_Output_Module.gif)
<br/><br/>

#### Troubleshooting
- Ensure that the monitors intended for output are properly connected and recognized by the system.
- Verify that the resolution settings for each output window are compatible with the connected monitors.
- Check if the flip and flop settings are correctly configured for the desired output orientation.
- Make sure that the Vsync settings are appropriate for the performance requirements of your application.


## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Addnew|Pulse| Adds a new output window. |
|Deletelast|Pulse| Deletes the last output window. |
|Header1|Header| Output Window 1 |
|Topselect1|TOP| The TOP to use for the output window. |
|Resolution1w|WH| The width resolution for the output window. |
|Resolution1h|WH| The height resolution for the output window. |
|Monitor1|Int| The monitor to use for the output window. |
|Fill1|Toggle| Indicates if the output window should be filled. |
|Vsync1|Menu| The Vsync setting for the output window. |
|Flip1|Menu| The flip setting for the output window. |
|Flop1|Menu| The flop setting for the output window. |
|Open1|Toggle| Indicates if the output window is open. |
|----------------------|------|---------------------------------|
|Header2|Header| Output Window 2 |
etc..