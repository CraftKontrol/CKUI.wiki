# CKLib UI Output Module
## Version 1.019
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Output](https://github.com/CraftKontrol/CKUI/wiki/Output)

This module is used in the CKLib UI system to handle output settings.
It allows to manage multiple output windows with different resolutions and settings.
It Connects directly to the CKLib UI system for seamless integration.

#### Usage
1. Add or remove outputs with the **+ / -** buttons of the *Output* sequence.
2. Ensure the Topselect parameter is set to the desired TOP for output.
3. Configure the resolution, monitor, and other settings for each output window as needed.
4. Press the Open toggle to activate the output window.
5. Turn NDI on to also send this output on the network, under the name set in Network Name.

![video of output monitor projector](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_Output_Module.gif)
<br/><br/>

#### Troubleshooting
- Ensure that the monitors intended for output are properly connected and recognized by the system.
- Verify that the resolution settings for each output window are compatible with the connected monitors.
- Check if the flip and flop settings are correctly configured for the desired output orientation.
- Make sure that the Vsync settings are appropriate for the performance requirements of your application.


## Parameters
The outputs are a parameter sequence: each output has the same block of parameters, numbered from 0 (`Output0...`, `Output1...`).

| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Output|Sequence| Adds or removes outputs. |
|Output0header|Header| Output number |
|Output0topselect|TOP| The TOP to use for the output. |
|Output0fill|Toggle| Fills the whole monitor. |
|Output0vsync|Menu| Vsync: Off, On or Half-Fps. |
|Output0flip|Menu| Flip: NoFlip, Flipx or Flipy. |
|Output0flop|Menu| Flop: NoFlop, BottomLeft or TopLeft. |
|Output0space|Header||
|Output0resolutionw|WH| The width resolution of the output. |
|Output0resolutionh|WH| The height resolution of the output. |
|Output0monitor|Int| The monitor to use for the output window. |
|Output0open|Toggle| Opens or closes the output window. |
|Output0ndi|Toggle| Sends the output over NDI. |
|Output0networkname|Str| NDI name seen on the network. |
|----------------------|------|---------------------------------|
|Output1header|Header| Next output, same parameters |
etc..
