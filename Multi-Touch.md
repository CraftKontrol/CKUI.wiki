# Multi Touch Input
## Version 1.005
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Sensors](https://github.com/CraftKontrol/CKUI/wiki/Sensors) > [Multi Touch](https://github.com/CraftKontrol/CKUI/wiki/Multi-Touch)

This module reads the fingers on a touch screen, or on a TUIO tracker. Several fingers work at the same time.

## Touch screen
For a touch screen or a touch frame in USB, seen by Windows.
1. Connect the USB cable of the touch screen. **Touch Screen** shows the number of fingers that it can read.
2. With several screens, tell Windows which one is the touch screen. If not, the fingers arrive on another screen:
   - close the outputs, then press **Set Touch Screen**,
   - the screens become white, one after the other, with a message. Touch the screen if it is the touch screen, or press **Enter** to go to the next one.

   > note: Windows 11 does not show *Tablet PC Settings* in its settings any more. This button starts the same tool. Without CKUI: press *Windows + R* and type `MultiDigiMon.exe -touch`. Do it again if you change the cable or the port.
3. Keep **Source** on *Touch Screen*, and choose the **Output** that is shown on this screen.
4. Press **Open Output**, then turn **Active** on.
5. Choose the scene **AnalyseTouch**: a blue circle follows each finger. The grid must cover the whole screen.

Without a touch screen, turn **Mouse** on: the left button works like one finger.

To use your own window in place of a CKUI output, turn **CKUI Output** off and choose it in **Window COMP**.

## TUIO
For a table or a tracker that sends [TUIO](https://www.tuio.org) messages on the network.
1. In the tracker, send the messages to the IP address of this computer, port 3333.
2. Set **Source** to *TUIO*, and turn **Active** on.

> note: the tracker must send messages even when nobody touches, as most of them do. If not, CKUI writes *Sensor lost*.

## Preview
The preview of the Sensors tab is a cameraViewport of the TouchDesigner Palette: the mouse orbits, pans and zooms like in the 3D viewers of TouchDesigner. It renders only when the sensor is active.

## Use the fingers in a scene
`op.Sensors.op('MultiTouch/out1')` has one sample for each finger:

| Channel | Description |
|---------|-------------|
|touch|1 = finger, 0 = nobody. There is always at least one sample: use this channel as the scale of your objects, they disappear when the finger is up|
|id|Number of the finger. It does not change until the finger is up|
|u, v|Position on the image, from 0 to 1. 0, 0 is the bottom left|
|tx, ty, tz|Position in the scene, under the finger, on the plane **Plane Z**|

To place an object under each finger, use *Instancing* on a Geometry COMP: `tx`, `ty`, `tz` for the translation, and `touch` for the three scales.

## Troubleshooting
- **Touch Screen shows Not connected:** check the USB cable, and the power of the touch frame.
- **The fingers are on the wrong screen:** do step 2 again.
- **The circle is mirrored:** use **Flip X** or **Flip Y**.
- **The circle is not under the finger:** turn **Mapping** off in the [Output](https://github.com/CraftKontrol/CKUI/wiki/Output) module. Its corners are not used here.
- **No finger at all:** the output must be open.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Active|Toggle|Reads the fingers|
|Source|Menu|Touch Screen: touch screen or touch frame in USB. TUIO: tracker on the network|
|Touchscreen|Str|Touch screen found by Windows|
|Settouchscreen|Pulse|Several screens: tells Windows which one is the touch screen. Touch it when the message is on it, press Enter on the others|
|Ckuioutput|Toggle|On: the fingers are read on a CKUI output. Off: on Window COMP|
|Ckoutput|Menu|Output shown on the touch screen|
|Openoutput|Pulse|Opens this output|
|Windowcomp|COMP|Your own window, when CKUI Output is Off|
|Mouse|Toggle|The left button of the mouse works like a finger. For tests|
|Port|Int|Port of the TUIO tracker, usually 3333|
|Flipx|Toggle|Mirrors the position, left and right|
|Flipy|Toggle|Mirrors the position, top and bottom|
|Planez|Float|tx, ty, tz are on this plane of the scene, in front of the camera|
