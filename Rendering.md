# CKLib UI Rendering Module
## Version 1.018
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Rendering](https://github.com/CraftKontrol/CKUI/wiki/Rendering)

This module renders the active scene of the [Content Manager](https://github.com/CraftKontrol/CKUI/wiki/Content-Manager), then applies the image effects.
It connects directly to the CKLib UI system for seamless integration.

![image of the Rendering tab](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_Rendering.png)
<br/><br/>

## Render
- All the scenes use the same camera, `Cameras/Camera` in this module. It looks at `Cameras/Lookat`.
- When the scene changes, the previous one fades into the new one during the *Transition Time* of the [State Machine](https://github.com/CraftKontrol/CKUI/wiki/System).
- **Source** replaces the scene by another image. Empty = the scene.

## Effects
A new project has only **Color**, the color corrections. Its default values do not change the image.

## Preview
In the Rendering tab, the preview shows the final image:
- the mouse wheel zooms where the cursor is,
- drag with the left or middle button to move the image,
- double-click or right-click to see the whole image again.

The zoom only changes the preview, not the render.

To add an effect, choose it in **Effect** and press **Add Effect**. It is copied in the project, after the others: the library is not needed on the exhibition computer.

Each effect has its column:
- the arrows move it. The image goes through the effects from left to right,
- the cross removes it, after a confirmation,
- **Bypass** turns it off: nothing is computed. The name becomes dark,
- **Amount** mixes the effect with the original image, from 0 to 1.

| Effect | Description |
|--------|-------------|
|Color|Brightness, contrast, gamma, black level, saturation and hue|
|HBAO|Soft shadows where the surfaces are close to each other|
|SSAO|Similar to HBAO, with the SSAO TOP of TouchDesigner and fewer settings|
|DOF|Depth of field: blurs what is far from the focus distance|
|Bloom|Glow around the bright areas|
|Starburst|Horizontal and vertical rays around the bright areas|
|AdvancedGlow|Glow and streaks, optionally for one color only|
|CameraFilter|Old camera and television: color shift, grain, dust, CRT lines|
|LUT|Color grading with a `.cube` file. Put it in the project folder. Colors brighter than 1 are cut to 1|
|Vignette|Darkens the edges of the image, or tints them|

The settings are the same for all the scenes. To keep them in `config.json`, select the effect in the *Auto Load* column of the [Config Dialog](https://github.com/CraftKontrol/CKUI/wiki/System).

The shaders of HBAO, DOF and Bloom come from [TouchDesigner_PostEffects](https://github.com/yasuhirohoshino/TouchDesigner_PostEffects) by Yasuhiro Hoshino, MIT License.

## Add your own effect
Make a folder in `TOX/UI/Rendering/Fx`, with a .tox of the same name: `Fx/MyEffect/MyEffect.tox`. It appears in the menu when the project starts. The component has:
- the tags `CKFx` and `CKLib`,
- one TOP input and one TOP output,
- a toggle named `Bypass`, and `Amount` if you want to mix it.

Use the render, the depth and the camera of this module, so that the effect works in every project:
```python
op.Rendering.op('RenderTop/render1')
op.Rendering.op('RenderTop/outDepthWorld')
op.Rendering.op('Cameras/Camera')
```
Put the parameters that nobody changes on a page named *Setup*: it is not shown.

## Troubleshooting
- **The menu does not contain my effect:** check the name of the folder and of the .tox, then restart the project.
- **The image is slow:** bypass the effects one by one, or lower the resolution, the anti-aliasing and the pixel format.
- **HBAO or SSAO change nothing:** they need 3D objects close to each other. A flat image has no shadow.
- **The LUT changes nothing:** the file is empty or not found, check *LUT File*.
- **The image is too bright:** lower the *Amount* of Bloom, Starburst and AdvancedGlow.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Resolutionw|WH|Width of the render|
|Resolutionh|WH|Height of the render|
|Aspect|Menu|Horizontal or Vertical: swaps width and height, and adapts the camera|
|Dither|Toggle|Dithering, reduces visible color steps|
|Antialiasing2|Menu|Anti-aliasing, from 1x (off) to 32x. Uses more GPU memory|
|Transparency|Menu|How transparent objects are sorted|
|Pixelformat|Menu|8bit, 16bit or 32bit per color. sRGB is the same as 8bit|
|Debug|Toggle|Also renders the Debug components of the Content Manager|
|Source|TOP|Image used in place of the scene. Empty = the scene|
|Effect|Menu|Effects of the library|
|Addeffect|Pulse|Adds this effect after the others|
|----------------------|------|---------------------------------|
|Page|Color|the Color settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Brightness|Float|Multiplies the image|
|Contrast|Float|1 = no change|
|Gamma|Float|Brightness of the middle tones|
|Blacklevel|Float|Darkens what is below this value|
|Saturation|Float|0 = black and white|
|Hueoffset|Float|Turns the colors, in degrees|
|----------------------|------|---------------------------------|
|Page|HBAO|the HBAO settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Resolution|Menu|Lower is faster|
|Steps|Int|Quality, along each direction|
|Directions|Int|Quality, number of directions|
|Radius|Float|Size of the shadows|
|Surfaceavoidangle|Float|Ignores the flat surfaces below this angle|
|Avoiddistance|Float|Ignores what is farther than this distance|
|Attenuation|Float|Less shadow with the distance|
|Blurradius|Int|Smooths the noise|
|Blursharpness|Float|Keeps the edges when it smooths|
|Render|TOP|Render TOP used for the depth, set automatically|
|Camera|COMP|Camera of the render, set automatically|
|Conbinewithcolor|Toggle|Multiplies the image by the shadows, keep it On|
|----------------------|------|---------------------------------|
|Page|SSAO|the SSAO settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Radius|Float|Size of the shadows|
|Contrast|Float|Strength of the shadows|
|Attenuation|Float|Less shadow with the distance|
|Surfaceavoidangle|Float|Ignores the flat surfaces below this angle|
|Blurradius|Float|Smooths the noise|
|Resolution|Menu|Lower is faster|
|Render|TOP|Render TOP used for the depth, set automatically|
|Camera|COMP|Camera of the render, set automatically|
|----------------------|------|---------------------------------|
|Page|DOF|the DOF settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Focusmode|Menu|How the focus distance is found: a position, a component, a point of the image, or Focus Distance|
|Targetworldpositionx|XYZW|Focus on this position|
|Targetworldpositiony|XYZW|Focus on this position|
|Targetworldpositionz|XYZW|Focus on this position|
|Targetcomp|COMP|Focus on this component|
|Targetscreenuvx|XYZW|Focus on what is at this point of the image|
|Targetscreenuvy|XYZW|Focus on what is at this point of the image|
|Focusdistance|Float|Distance from the camera|
|Focusareawidth|Float|Depth of the sharp area|
|Debug|Toggle|Shows how the effect sees the image|
|Camera|COMP|Camera of the render, set automatically|
|----------------------|------|---------------------------------|
|Page|Bloom|the Bloom settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Threshold|Float|Only what is brighter than this glows|
|Intensity|Float|Strength of the glow|
|Usecurve|Toggle|Softer start around the threshold|
|Softknee|Float|Width of this softer start|
|Method|Menu|Shape of the glow|
|Rotate|Float|Angle of the glow, when the method is not round|
|Brightness|Float|Brightness of the glow|
|Gamma|Float|Gamma of the glow|
|Contrast|Float|Contrast of the glow|
|Combinewithcolor|Toggle|Adds the glow to the image, keep it On|
|----------------------|------|---------------------------------|
|Page|Starburst|the Starburst settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Threshold|Float|Only what is brighter than this makes a star|
|Opacity|Float|Strength of the rays|
|Size|Float|Length of the rays, in pixels|
|----------------------|------|---------------------------------|
|Page|AdvancedGlow|the AdvancedGlow settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Size|Float|Size of the glow|
|Streakness|Float|Stretches the glow in streaks|
|Treshold|Float|Only what is brighter than this glows|
|Level|Float|Strength of the glow|
|Maincolorr|RGBA|Color of the glow|
|Maincolorg|RGBA|Color of the glow|
|Maincolorb|RGBA|Color of the glow|
|Monochrome|Toggle|Uses only the luminance of the image|
|Colorselect|Toggle|Only the color below glows|
|Colorpickerr|RGBA|The color that glows|
|Colorpickerg|RGBA|The color that glows|
|Colorpickerb|RGBA|The color that glows|
|Tolerance|Float|How close to this color|
|Debug|Toggle|Shows how the effect sees the image|
|----------------------|------|---------------------------------|
|Page|CameraFilter|the CameraFilter settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Inner|Float|Start of the color shift, from the center|
|Outer|Float|End of the color shift|
|Red|Float|Shift of the red|
|Green|Float|Shift of the green|
|Blue|Float|Shift of the blue|
|Glitch|Float|Digital glitches|
|Shiftbypass|Toggle|Turns the color shift off|
|Shiftdebug|Toggle|Shows only the color shift|
|Tolerance|Float|Dark areas that receive the grain|
|Grainpower|Float|Strength of the grain|
|Grainbypass|Toggle|Turns the grain off|
|Graindebug|Toggle|Shows only the grain|
|Fequency|Float|How often the dust appears|
|Opacity|Float|Opacity of the dust|
|Dustbypass|Toggle|Turns the dust off|
|Dustdebug|Toggle|Shows only the dust|
|Deformation|Float|Curve of the screen|
|Crtlines|Float|Strength of the lines|
|Interference|Float|Strength of the interference|
|Wavelength|Float|Size of the interference|
|Tvbypass|Toggle|Turns the TV filter off|
|Tvdebug|Toggle|Shows only the TV filter|
|----------------------|------|---------------------------------|
|Page|LUT|the LUT settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|File|File|LUT file: .cube, .3dl, .csp... Put it in the project folder. Empty = no change|
|Interpolation|Menu|How the colors between two points of the LUT are computed. Tetrahedral is the best for a 3D LUT|
|----------------------|------|---------------------------------|
|Page|Vignette|the Vignette settings |
|Bypass|Toggle|On: the image passes without the effect, nothing is computed|
|Amount|Float|Mix: 0 = original image, 1 = full effect|
|Size|Float|Size of the bright area, in fraction of the image|
|Softness|Float|Width of the gradient|
|Centerx|XYZW|Moves the center, 0 = center of the image|
|Centery|XYZW|Moves the center, 0 = center of the image|
|Edgecolorr|RGBA|Color of the edges, black = dark edges|
|Edgecolorg|RGBA|Color of the edges, black = dark edges|
|Edgecolorb|RGBA|Color of the edges, black = dark edges|
