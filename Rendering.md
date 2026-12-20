# CKLib UI Rendering Module
## Version 1.013
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Rendering](https://github.com/CraftKontrol/CKUI/wiki/Rendering)

This module is used in the CKLib UI system to handle rendering settings.
It allows to manage a single rendering context with different quality and performance settings.
It connects directly to the CKLib UI system for seamless integration.

<img width="860" height="512" alt="Rendering module interface" src="https://github.com/user-attachments/assets/6774e23f-21d3-49d1-b18b-6675900d3efc" />
<br/><br/>

The rendering module provides parameters to adjust the main rendering and generic post processing effects settings.
- The Render page allows to adjust the main rendering settings such as resolution, aspect ratio, antialiasing, pixelformat etc.
- The Bloom page allows to adjust the Bloom effect settings.
- The Starburst page allows to adjust the Starburst effect settings.

#### Troubleshooting
- Ensure that the resolution settings are compatible with the connected monitors.
- Verify that the antialiasing settings are appropriate for the performance requirements of your application.
- Check if the post processing effects settings are correctly configured for the desired visual output.
- Ensure the bloom and starburst effects are not set too high, which could burn out the image.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Page|Render|the main settings |
|Resolutionw|WH||
|Resolutionh|WH||
|Aspect|Menu||
|Dither|Toggle||
|Antialiasing2|Menu||
|Transparency|Menu||
|Pixelformat|Menu||
|Debug|Toggle||
|----------------------|------|---------------------------------|
|Page|HBAO|the HBAO settings |
|Render|TOP|the render TOP for the effect |
|Camera|COMP|the camera component |
|Resolution|Menu|the resolution settings |
|Steps|Int|the number of steps for the effect |
|Directions|Int|the number of directions for the effect |
|Radius|Float|the radius of the effect |
|Surfaceavoidangle|Float|the surface avoid angle |
|Avoiddistance|Float|the avoid distance |
|Attenuation|Float|the attenuation |
|Blurradius|Int|the blur radius |
|Blursharpness|Float|the blur sharpness |
|Conbinewithcolor|Toggle|combine with color |
|----------------------|------|---------------------------------|
|Page|Bloom|the Bloom settings |
|Threshold|Float|the threshold for the effect |
|Intensity|Float|the intensity of the effect |
|Usecurve|Toggle|use a curve for the effect |
|Softknee|Float|the soft knee for the effect |
|Method|Menu|the method for the effect |
|Rotate|Float|the rotation for the effect |
|Brightness|Float|the brightness for the effect |
|Gamma|Float|the gamma for the effect |
|Contrast|Float|the contrast for the effect |
|Combinewithcolor|Toggle|combine with color |
|----------------------|------|---------------------------------|
|Page|Starburst|the Starburst settings |
|Starburst|Header||
|Threshold|Float|the threshold for the effect |
|Opacity|Float|the opacity for the effect |
|Size|Float|the size for the effect |