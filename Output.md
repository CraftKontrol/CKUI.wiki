# CKLib UI Output Module
## Version 1.029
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

At startup, the outputs that are On open automatically, with the settings of config.json.

#### Mapping
Press **Edit Corners** on an output to open the mapping view, and adapt the image to your surface.
- Drag the 4 corners with the mouse, or type their position (0 to 1). A frame shows the edges of the image on the output.
- Keyboard: **Tab** selects the next corner (orange), the **arrows** move it by 1 pixel of the output. Click on the image first if the keys do nothing.
- **Mapping** turns the deformation on or off. Off by default: turn it on to see the result.
- **Reset Corners** puts the corners back on the edges of the output.
- **Rotate 45°** turns the corners around their center. **Flip X** (left / right) and **Flip Y** (top / bottom) mirror the image as seen on the output, the corners stay in place.
- Press **Close mapping** to come back to the outputs.

Each output has its own corners. Save them for the venue with *Save Config* (System).
> note: NDI sends the image without the mapping.

#### Troubleshooting
- If a corner is out of the mapping view, type its position or press Reset Corners.
- If an output does not open, read the Logger: the monitor may not be connected. The first monitor is 0.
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
|Output0fill|Toggle| Fills the whole monitor, in exclusive full screen. |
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
|Output0editcorners|Pulse| Opens or closes the mapping view. |
|Output0mapping|Toggle| Mapping view: deforms the image with the 4 corners. |
|Output0bottomleft, bottomright, topright, topleft|XY| Mapping view: position of each corner, from 0 to 1. |
|Output0resetcorners|Pulse| Mapping view: puts the corners back on the edges. |
|Output0rotatecorners|Pulse| Mapping view: turns the corners by 45 degrees. |
|Output0flipcornersx, flipcornersy|Pulse| Mapping view: mirrors the image. |
|----------------------|------|---------------------------------|
|Output1header|Header| Next output, same parameters |
etc..
