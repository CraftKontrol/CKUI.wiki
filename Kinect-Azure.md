# Kinect Azure In TOP
## Version 1.055
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Sensors](https://github.com/CraftKontrol/CKUI/wiki/Sensors) > [Kinect Azure](https://github.com/CraftKontrol/CKUI/wiki/Kinect-Azure)

All in One Kinect Azure Management for TouchDesigner.
It handles device connection, parameter changes, data streaming and point cloud preview and visualization.
It has a integrated bounding box system to crop the depth data.
> note: This component does not require the kinect sdk to be installed on the machine.

Features:
- Kinect Azure device connection management
- Depth, Color, IR, Body Index, Point Cloud and Body data streaming
- Integrated bounding box system for depth cropping
- Point Cloud preview and visualization
- Parameter change handling and device configuration
- Real-time data processing and output

## Usage
1. Connect the Kinect Azure device via Bluetooth using the Relay Address.
2. Ensure the Active Device toggle is enabled to activate the Kinect Azure device.

![Kinect device activation](https://github.com/user-attachments/assets/2cf24c18-fc34-4f85-91fc-694336553960)
<br/><br/>

The Kinect tab is divided in two areas : Parameters and the Viewer.
> * The Parameters area allows to configure the Kinect Azure device settings, streams, body tracking and calibration.
> * The Viewer area provides a real-time preview of the selected data stream (Point Cloud, Body Tracking).

> note: the viewer is a cameraViewport of the TouchDesigner Palette: the mouse orbits, pans and zooms like in the 3D viewers of TouchDesigner. It renders only when the sensor is active.



The Yellow box in the viewer represents the bounding box used for depth cropping.
Everything outside of this box will be ignored in the depth data.

3. Calibrate the Kinect Azure device using the Calibration page.

<img width="402" height="406" alt="Kinect calibration interface" src="https://github.com/user-attachments/assets/8741dc4a-b4ed-4791-8722-29ff92eb01c3" />
<br/><br/>

The Calibration page allows to adjust the position, rotation and scale of the Point Cloud and the Bounding Box separately.

- Use the Transform settings to adjust the Point Cloud position, rotation and scale.
> * it must be adjusted to match the physical position of the Kinect Azure device in the real world.
> * The real world ground plane should align with the Bounding Box base.

![Kinect transform calibration](https://github.com/user-attachments/assets/3a72339a-d589-4dff-a585-0f448e795c3f)
<br/><br/>

- Use the Bounding Box settings to adjust the Bounding Box position, rotation and scale.
> * it must be adjusted to define the area of interest for depth data cropping.

![Kinect bounding box calibration](https://github.com/user-attachments/assets/bfad6727-8152-4738-a453-4846deda73b5)
<br/><br/>

## Troubleshooting
- Ensure the Kinect Azure device is properly connected and powered on.
- Ensure the Bounding Box corresponds to your area of interest.
- Ensure there are no obstructions between the Kinect Azure device and the tracked area.
- Ensure there are no undesired objects inside the Bounding Box that could interfere with interactive features.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Page|Setup| The current setup page. |
|Deviceheader|Header||
|Relayaddress|Str| The IP address of the Kinect Azure Relay Bluetooth device. |
|Activedevice|Toggle| Indicates if the Kinect Azure device is active. |
|Sensor|StrMenu| The Kinect Azure sensor to use, when several are connected. |
|Fps|Menu| The frames per second (FPS) for the sensor. |
|Colorres|Menu| The resolution for the color stream. |
|Depthmode|Menu| The mode for the depth stream. |
|----------------------|------|---------------------------------|
|Page|Streams| The current streams page. |
|Colorheader|Header||
|Remapimagecolor|Toggle| Indicates if the color image should be remapped. |
|Bodyimagecolor|Toggle| Indicates if the body image should be remapped. |
|Mirrorimagecolor|Toggle| Indicates if the color image should be mirrored. |
|Pointcloudheader|Header||
|Activepointcloud|Toggle| Indicates if the point cloud is active. |
|Remapimagepointcloud|Toggle| Indicates if the point cloud image should be remapped. |
|Bodyimagepointcloud|Toggle| Indicates if the body image should be remapped. |
|Mirrorimagepointcloud|Toggle| Indicates if the point cloud image should be mirrored. |
|Playerindexheader|Header||
|Activeplayeridx|Toggle| Indicates if the player index is active. |
|Remapimageplayeridx|Toggle| Indicates if the player index image should be remapped. |
|Bodyimageplayeridx|Toggle| Indicates if the body image should be remapped. |
|Mirrorimageplayeridx|Toggle| Indicates if the player index image should be mirrored. |
|----------------------|------|---------------------------------|
|Page|Body Tracking| The current body tracking page. |
|Setupheader|Header| |
|Modelpath|File| The file path to the body tracking model. |
|Proccessingmode|Menu| The processing mode for body tracking. |
|Gpu|Int| The GPU index to use for processing. |
|Orientation|Menu| The orientation of the body tracking. |
|Boodytrackingchopheader|Header||
|Activechopdata|Toggle| Indicates if the body tracking CHOP data is active. |
|Maxplayers|Int| The maximum number of players to track. |
|Relbonerotations|Toggle| Indicates if relative bone rotations are used. |
|Worldspace|Toggle| Indicates if world space coordinates are used. |
|----------------------|------|---------------------------------|
|Page|Calibration| The current calibration page. |
|Transformheader|Header| Point Cloud Transform Settings |
|Tpointsx|XYZ| Point Cloud Transform X |
|Tpointsy|XYZ| Point Cloud Transform Y |
|Tpointsz|XYZ| Point Cloud Transform Z |
|Rpointsx|XYZ| Point Cloud Rotation X |
|Rpointsy|XYZ| Point Cloud Rotation Y |
|Rpointsz|XYZ| Point Cloud Rotation Z |
|Spointsx|XYZ| Point Cloud Scale X |
|Spointsy|XYZ| Point Cloud Scale Y |
|Spointsz|XYZ| Point Cloud Scale Z |
|Scalepoints|Float| Point Cloud Scale |
|Ppointsx|XYZ| Point Cloud Position X |
|Ppointsy|XYZ| Point Cloud Position Y |
|Ppointsz|XYZ| Point Cloud Position Z |
|Boundingboxheader|Header| Bounding Box Settings |
|Active|Toggle| Indicates if the bounding box is active. | 
|Tbbx|XYZ| Bounding Box Transform X |
|Tbby|XYZ| Bounding Box Transform Y |
|Tbbz|XYZ| Bounding Box Transform Z |
|Rbbx|XYZ| Bounding Box Rotation X |
|Rbby|XYZ| Bounding Box Rotation Y |
|Rbbz|XYZ| Bounding Box Rotation Z |
|Sbbx|XYZ| Bounding Box Scale X |
|Sbby|XYZ| Bounding Box Scale Y |
|Sbbz|XYZ| Bounding Box Scale Z |
|Pbbx|XYZ| Bounding Box Position X |
|Pbby|XYZ| Bounding Box Position Y |
|Pbbz|XYZ| Bounding Box Position Z |
|Scalebb|Float| Bounding Box Scale |