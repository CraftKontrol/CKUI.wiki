# Multi Lidar Area Blob
## Version 1.031
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Sensors](https://github.com/CraftKontrol/CKUI/wiki/Sensors) > [Multi Lidar Area Blob](https://github.com/CraftKontrol/CKUI/wiki/MultiLidarAreaBlob)

Manage Multiple Lidars in One Area with Blob Detection in World Space.
- It handles area blob detection in world space with multiple lidars.
- It allows to manage the area size and lidars placement.

Features:
- Multi-lidars blob detection
- Dynamic area management
- Blob detection and tracking
- Viewer for debugging and visualization

<img width="960" height="420" alt="Multi Lidar interface overview" src="https://github.com/user-attachments/assets/f5917611-fe8c-49c1-ac63-78d2f846a75c" />
<br/><br/>

## Usage & Calibration

1. Open the AnalyseLidar scene in the State Machine Interface.

<img width="205" height="198" alt="AnalyseLidar scene selection" src="https://github.com/user-attachments/assets/0eae79c9-6e81-4496-8e98-9cd83ed60ad9" />
<br/><br/>

2. Go to the output tab and open the desired output on your desired monitor.

<img width="712" height="400" alt="Output configuration interface" src="https://github.com/user-attachments/assets/b033a586-5cfc-42a6-a9e2-1cbf1287dda3" />
<br/><br/>

3. Go to the sensors tab to setup the MultiLidarAreaBlob Module.
4. Ensure the Active toggle is enabled and Debug disabled.
5. Adjust the Area Scale to fit your area size in world units (meters).

<img width="402" height="183" alt="Area scale configuration" src="https://github.com/user-attachments/assets/499a7d72-0bf0-41a2-9a78-84611c97331f" />
<br/><br/>

6. Connect a Lidar Hokuyo sensor with ethernet to your computer.
> - Put the right IP address in the Lidar CHOP.
> - Add the lidar chop to the Lidar Chop parameter in the Sensors Interface.

<img width="407" height="198" alt="Lidar sensor configuration" src="https://github.com/user-attachments/assets/e2daf9f4-e79c-408c-8de7-c19b6ac424af" />
<br/><br/>

7. Adjust each Sensor position and rotation to match the physical placement of the lidars in the real world.
8. Once your setup is done:
> - use the Render Scale Multiplicator to fit manually the scale of the rendered area
> - Adjust the correction to fit the exact detected data and the monitored area if needed.

![Multi Lidar calibration process](https://github.com/user-attachments/assets/e3b17987-f382-413a-a9ef-75e56064585c)
<br/><br/>

## Preview
The preview of the Sensors tab is a cameraViewport of the TouchDesigner Palette: the mouse orbits, pans and zooms like in the 3D viewers of TouchDesigner. It renders only when the sensor is active.

## Troubleshooting
- Ensure the Lidar sensors are properly connected and powered on.
- Ensure the Area Scale corresponds to your monitored area size.
- Ensure the Sensors positions and rotations match the physical placement of the lidars.
- Ensure there are no obstructions between the Lidars and the monitored area.
- Ensure the lidars are properly aligned in all axis and stabilized to avoid data inconsistencies.
- Ensure the parameters in the Sensors tab are properly configured for your setup.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Mainarea|Header||
|Active|Toggle| Indicates if the main sensor & blob tracking is active |
|Debug|Toggle| Indicates if debugging mode is enabled |
|Areascalemw|WH| Width of the area in world units |
|Areascalemh|WH| Height of the area in world units |
|Renderscalemultiplicator|Float| Multiplier for render scale |
|Maxblobs|Int| Maximum number of blobs to detect |
|Maxpointdistanceinblob|Float| Maximum distance between points in a blob |
|Maxblobmovement|Float| Maximum allowed movement of a blob between frames |
|Sensors|Sequence| Add or remove sensors |
|Sensors0sensor|Header||
|Sensors0lidar|CHOP| Sensor input for lidar data |
|Sensors0invertx|Toggle| Invert the X axis of the sensor data |
|Sensors0inverty|Toggle| Invert the Y axis of the sensor data |
|Sensors0correctionx|XY| Correction values for X axis |
|Sensors0correctiony|XY| Correction values for Y axis |
|Sensors0sensorpositionx|XY| X position of the sensor in world space |
|Sensors0sensorpositiony|XY| Y position of the sensor in world space |
|Sensors0rotation|Float| Rotation of the sensor in degrees |