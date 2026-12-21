# Leap Motion Input
## Version 1.026
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Sensors](https://github.com/CraftKontrol/CKUI/wiki/Sensors) > [Leap Motion](https://github.com/CraftKontrol/CKUI/wiki/Leap-Motion)

This module reads the hands with a Leap Motion: the palms, and all the bones to move two rigged 3D hands.
> note: The Leap Motion sensor need a driver installed on the computer to work properly. [Leap Motion Driver](https://www.ultraleap.com/downloads/leap-motion-controller-2/)

![image of the Leap Motion module](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_LeapHands.png)
<br/><br/>

## Usage
1. Connect the Leap Motion to your computer.
2. Turn **Active** on, and set **Debug** to *Input*. Your hands appear in the preview.
3. Choose the scene **AnalyseLeap**: the 3D hands are shown where the module places them in the scene.
4. Adjust **Position**, **Rotation** and **Scale** to fit the rendering space. **Mirror X** mirrors left and right.

Without sensor, set **Debug** to *OneHand* or *TwoHands*: hands open and close by themselves.

When the sensor is not sure of a hand, this hand keeps its last pose. When it does not see it, the hand is hidden. Turn **Hide Lost Hands** off to keep it.

## Preview
The preview of the Sensors tab is a cameraViewport of the TouchDesigner Palette: the mouse orbits, pans and zooms like in the 3D viewers of TouchDesigner. It renders only when the sensor is active.

## Use the hands in a scene

| Output | Description |
|--------|-------------|
|`op.Sensors.op('Leap1/OutPositions')`|Position of the palms, `hand0` and `hand1`, placed with Position, Rotation, Scale and Mirror X|
|`op.Sensors.op('Leap1/OutTracking')`|1 when the hand is seen|
|`op.Sensors.op('Leap1/OutVelocity')`|Speed of the palms|
|`op.Sensors.op('Leap1/OutHands')`|`handl0` (left) and `handr0` (right): `tracking`, `pinch` and `grab` (0 open, 1 closed), palm, wrist and fingers, in meters from the sensor|

`hand0` is the first hand seen, left or right. In `OutHands`, the left and the right hand are always separated.

## Your own hands
1. Put your rigged models in your scene.
2. Choose them in **Left Hand** and **Right Hand**, then press **Initialize**. They are placed like `OutPositions`.
3. If the fingers do not bend well, adjust the page **Rig**.

The bones must have these names, with or without `L_` and `R_` before:
- `wrist`, `palm`
- `thumb_meta`, `thumb_a`, `thumb_b`
- `index_a`, `index_b`, `index_c`, and the same for `middle`, `ring` and `pinky`

The models are in centimeters. You can start from `LowPoly_Rigged_Hand_Left.fbx` and `LowPoly_Rigged_Hand_Right.fbx`, in `TOX/Rig/LeapHandController/ModelsAssets`.

## Troubleshooting
- Ensure the Leap Motion sensor is properly connected and recognized by your computer, in the Ultraleap control panel.
- Ensure **Active** is on and **Debug** is *Input*.
- Ensure there are no obstructions in front of the Leap Motion sensor.
- **The hands are tilted:** adjust **Sensor Orientation** in the page *Rig*.
- **My model does not move:** read the Logger, it gives the bones that are not found.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Activedevice|Toggle|Indicates whether the Leap Motion device is active.|
|Debug|Menu|Enables or disables debug mode for the Leap Motion input.|
|Positionx|XYZW|Position of the hands in the scene|
|Positiony|XYZW|Position of the hands in the scene|
|Positionz|XYZW|Position of the hands in the scene|
|Rotationx|XYZW|Rotation of the hands in the scene|
|Rotationy|XYZW|Rotation of the hands in the scene|
|Rotationz|XYZW|Rotation of the hands in the scene|
|Scalex|XYZW|Scale of the hands in the scene|
|Scaley|XYZW|Scale of the hands in the scene|
|Scalez|XYZW|Scale of the hands in the scene|
|Mirrorx|Toggle|Indicates whether the Leap Motion device's X axis is mirrored.|
|Hidelost|Toggle|A hand that the sensor does not see is hidden|
|Lefthand|COMP|Your own left hand model, with the same bone names as LowPoly_Rigged_Hand. Optional|
|Righthand|COMP|Your own right hand model. Optional|
|Initialize|Pulse|Connects your models to the sensor. Done at startup too|
|Sensororientation|Float|Tilt of the sensor, in degrees|
|Handsrotationoffsetx|XYZW|Rotation added to the palms, to match the model|
|Handsrotationoffsety|XYZW|Rotation added to the palms, to match the model|
|Handsrotationoffsetz|XYZW|Rotation added to the palms, to match the model|
|Proximalmulti|Float|Fingers: how much the first bone bends|
|Intermediatemulti|Float|Fingers: how much the second bone bends|
|Distalmulti|Float|Fingers: how much the last bone bends|
|Thumbmetamultirotz|Float|Thumb: how much the base bends|
|Thumbproximalmulti|Float|Thumb: how much the first bone bends|
|Thumbintermediatemulti|Float|Thumb: how much the last bone bends|
|Thumbmetaoffsety|Float|Thumb: rotation added to the base, in degrees|
|Thumbmetaoffsetz|Float|Thumb: rotation added to the base, in degrees|
