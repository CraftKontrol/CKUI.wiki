# CKLib UI Sensors Module
## Version 1.047
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Sensors](https://github.com/CraftKontrol/CKUI/wiki/Sensors)

This module is used in the CKLib UI system to handle sensor inputs.
It allows to manage multiple sensor inputs such as Kinect, Lidar, and others.

## Getting Started

The main interface of the CKLib UI Sensors Module is the "Sensors" Tab.

<img width="720" height="360" alt="Sensors module interface" src="https://github.com/user-attachments/assets/5b27cc3b-71dc-4d72-a2c4-b7746b41a410" />
<br/><br/>

The Sensors Tab provides access to various sensor input configurations and settings.
It automatically detects connected Modules and allows to configure them.
All CKLib UI Sensors Modules appear on the top menu bar for easy access.

## Preview
Each sensor shows its preview next to its parameters. The sensors of the library use the cameraViewport of the TouchDesigner Palette: the mouse orbits, pans and zooms like in the 3D viewers of TouchDesigner. It renders only when the sensor is active.

## Connection
CKUI checks every second that each active sensor sends data. A lost sensor is written in the Logger and shown at the top left of the UI, in place of "State Machine". The scene does not change.

## Analysis scenes
Each sensor brings its own analysis scene. It is added to the [Content Manager](https://github.com/CraftKontrol/CKUI/wiki/Content-Manager) when the sensor is in the project, and removed with it.

## Add your own sensor
Put a component in the Sensors module, with the tag `CKSensor`. It can contain:
- an analysis scene, with the tag `CKUI_Analyse`,
- a CHOP named `Alive`, with counters that move when data arrives.

## Sensor Modules

- [Kinect Azure](https://github.com/CraftKontrol/CKUI/wiki/Kinect-Azure)
- [Multi Lidar Area Blob](https://github.com/CraftKontrol/CKUI/wiki/MultiLidarAreaBlob)
- [Leap Motion](https://github.com/CraftKontrol/CKUI/wiki/Leap-Motion)
- [Multi Touch](https://github.com/CraftKontrol/CKUI/wiki/Multi-Touch)
- [Serial](https://github.com/CraftKontrol/CKUI/wiki/Serial)
