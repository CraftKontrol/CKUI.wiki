# CKLib UI Project Manager Module
## Version 1.021
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Project Manager](https://github.com/CraftKontrol/CKUI/wiki/ProjectManager)

It's a TouchDesigner project configurator tool that helps manage project dependencies, configurations, and repositories. 
It provides an easy way to set up and maintain a TouchDesigner projects with the necessary packages and settings.

It does the following:
- Check for saved project location / Open Popup to set project location if not found
- Check for Logger installation paths / Set Logger path if not found
- Check for config.json file / Create config.json file if not found
- Check for gitignore file / Create gitignore file if not found
- Check for git installation / Install git if not found
- Check for libraries folder
- Clone required libraries on demand
- Show IP addresses for local network access
- Check for WebLogger module installation

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Info|Str| display the main status |
|Manualsetup|Pulse| start manual setup |
|Logger|Str| display the Logger status |
|Systeminfos|Header||
|Ipaddress1|Str| display the first IP address |
|Ipaddress2|Str| display the second IP address  etc...|
|Librariesheader|Header||
|Libraries|Folder| set the libraries folder |
|Ckui|Str| Ckui library status |
|Downloadckui|Pulse| start download of Ckui library |
|Ggen|Str| Ggen library status |
|Downloadggen|Pulse| start download of Ggen library |
|Terrain|Str| Terrain library status |
|Downloadterrain|Pulse| start download of Terrain library |
|Cktdlibrary|Str| Cktd library status |
|Downloadcktd|Pulse| start download of Cktd library |