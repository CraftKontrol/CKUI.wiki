# Multi Lidar Area Blob
## Version 1.022
### Author: Arnaud Cassone © Artcraft Visuals
Manage Multiple Lidars in One Area with Blob Detection in World Space.
It handles area blob detection in world space with multiple lidars.
It allows to manage the area size and lidars placement.

Features:
- Multi-lidars blob detection
- Dynamic area management
- Blob detection and tracking
- Viewer for debugging and visualization


## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Mainarea|Header||
|Active|Toggle||
|Debug|Toggle||
|Areascalemw|WH||
|Areascalemh|WH||
|Renderscalemultiplicator|Float||
|Maxblobs|Int||
|Maxpointdistanceinblob|Float||
|Maxblobmovement|Float||
|Sensors|Sequence||
|Sensors0sensor|Header||
|Sensors0lidar|CHOP||
|Sensors0invertx|Toggle||
|Sensors0inverty|Toggle||
|Sensors0correctionx|XY||
|Sensors0correctiony|XY||
|Sensors0sensorpositionx|XY||
|Sensors0sensorpositiony|XY||
|Sensors0rotation|Float||