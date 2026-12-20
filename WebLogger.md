# CKLib UI WebLogger Module
## Version 1.032
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [WebLogger](https://github.com/CraftKontrol/CKUI/wiki/WebLogger)

This module is used in the CKLib UI system to provide a web-based logger interface for monitoring TouchDesigner performance on the local network.
It needs the Project Manager module to provide the IP address information and Logger.

## Usage

<img width="900" height="512" alt="WebLogger interface" src="https://github.com/user-attachments/assets/633717fa-ded5-4ab9-b796-8e0c389a5bc9" />
<br/><br/>

The WebLogger module can be accessed via a web browser on any device connected to the same local network as the TouchDesigner instance running the CKLib UI system.

To access the WebLogger, open a web browser and go to the computer IP address followed by the specified Port number (default is 10980).
> For example: `http://192.168.1.100:10980`

The WebLogger interface provides real-time monitoring of various performance metrics, including:
- Frame Rate (FPS)
- Frame time and dropped frames
- GPU memory
- CPU memory
- IP addresses

It also displays detailed logs of TouchDesigner operations, allowing to see the last actions and events that occurred.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Active|Toggle| indicates whether the WebLogger is active. |
|Port|Int| specifies the port number on which the WebLogger listens. |