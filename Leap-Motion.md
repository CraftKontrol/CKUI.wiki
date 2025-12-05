# Leap Motion Input
## Version 1.02
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Sensors](https://github.com/CraftKontrol/CKUI/wiki/Sensors) > [Leap Motion](https://github.com/CraftKontrol/CKUI/wiki/Leap-Motion)

This module is used in the CKLib UI system to handle Leap Motion sensor inputs.
It allows to manage the Leap Motion sensor and retrieve hand tracking data for interactive applications.
> note: The Leap Motion sensor need a driver installed on the computer to work properly. [Leap Motion Driver](https://www.ultraleap.com/downloads/leap-motion-controller-2/)

<img width="960" height="420" alt="Leap Motion interface overview" src="https://github.com/user-attachments/assets/20b846fc-c7a6-4fd1-be88-14a7a96d8745" />
<br/><br/>

## Usage
1. Connect the Leap Motion sensor to your computer.
2. Ensure the Activedevice parameter is set to enable.
3. Ensure the debug mode is set to input to visualize the tracking data.

<img width="393" height="162" alt="Leap Motion debug settings" src="https://github.com/user-attachments/assets/6af3bd40-7910-4022-b0a7-ccde4c882bbd" />
<br/><br/>

4. Adjust the Position, Rotation, and Scale parameters as needed to fit the rendering space.
5. Use the Mirrorx parameter to mirror the X axis if required by your application.

## Troubleshooting
- Ensure the Leap Motion sensor is properly connected and recognized by your computer.
- Ensure the Activedevice parameter is enabled.
- Ensure there are no obstructions in front of the Leap Motion sensor.  
- Ensure the Leap Motion software is installed and up to date.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Activedevice|Toggle|Indicates whether the Leap Motion device is active. |
|Debug|Menu| Enables or disables debug mode for the Leap Motion input. |
|Positionx|XYZ| The X coordinate of the Leap Motion device's position. |
|Positiony|XYZ| The Y coordinate of the Leap Motion device's position. |
|Positionz|XYZ| The Z coordinate of the Leap Motion device's position. |
|Rotationx|XYZ| The rotation around the X axis of the Leap Motion device. |
|Rotationy|XYZ| The rotation around the Y axis of the Leap Motion device. |
|Rotationz|XYZ| The rotation around the Z axis of the Leap Motion device. |
|Scalex|XYZ| The scale factor along the X axis of the Leap Motion device. |
|Scaley|XYZ| The scale factor along the Y axis of the Leap Motion device. |
|Scalez|XYZ| The scale factor along the Z axis of the Leap Motion device. |
|Mirrorx|Toggle| Indicates whether the Leap Motion device's X axis is mirrored. |