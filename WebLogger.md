# CKLib UI WebLogger Module
## Version 1.037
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

On the computer of the project, **Open In Browser** opens the page at `http://localhost:port`.

The WebLogger interface provides real-time monitoring of various performance metrics, including:
- Frame Rate (FPS)
- Frame time
- GPU memory
- CPU memory
- IP addresses

The page adapts to computers and phones, and works without internet.

It also displays detailed logs of TouchDesigner operations, allowing to see the last actions and events that occurred.

Several browsers can be connected at the same time, they all receive the messages.

The messages can be searched and filtered by level. The page keeps the last 200 messages received since it was opened.

## Remote control
Open the same page on a phone connected to the same network:
- choose a scene: the active scene is blue,
- **Reset the active scene** starts it again, after a confirmation,
- **Master volume**: from -60 dB (silence) to +8 dB, 0 is the original level,
- **Outputs**: open or close each output. An open output is blue,
- **Perform mode**: protects the output chosen in the UI module. This output must be open. Press again to release it.

The remote control works only with a password. Each action is written in the Logger, except the volume.

## Password
Write the password in `config.json`, then restart the project:
```json
"WebLogger": { "Password": "..." }
```
The browser asks for it when the page opens. The user name is free, only the password is checked. Empty = no password.
> note: the page uses http, not https. Use it on a local network that you trust.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Active|Toggle| indicates whether the WebLogger is active. |
|Port|Int| specifies the port number on which the WebLogger listens. |
|Openbrowser|Pulse| opens the page of this computer, `http://localhost:port`, in the default browser. |