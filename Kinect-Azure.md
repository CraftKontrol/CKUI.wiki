# Kinect Azure In TOP
## Version 1.046
### Author: Arnaud Cassone © Artcraft Visuals
All in One Kinect Azure Management for TouchDesigner.
It handles device connection, parameter changes, data streaming and point cloud preview and visualization.
It has a integrated bounding box system to crop the depth data.

Features:
- Kinect Azure device connection management
- Depth, Color, IR, Body Index, Point Cloud and Body data streaming
- Integrated bounding box system for depth cropping
- Point Cloud preview and visualization
- Parameter change handling and device configuration
- Real-time data processing and output
#
#
#
#
#
#
#
#
#
#
#
## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Deviceheader|Header||
|Relayaddress|Str||
|Activedevice|Toggle||
|Sensor|StrMenu||
|Fps|Menu||
|Colorres|Menu||
|Depthmode|Menu||
|Colorheader|Header||
|Remapimagecolor|Toggle||
|Bodyimagecolor|Toggle||
|Mirrorimagecolor|Toggle||
|Pointcloudheader|Header||
|Activepointcloud|Toggle||
|Remapimagepointcloud|Toggle||
|Bodyimagepointcloud|Toggle||
|Mirrorimagepointcloud|Toggle||
|Playerindexheader|Header||
|Activeplayeridx|Toggle||
|Remapimageplayeridx|Toggle||
|Bodyimageplayeridx|Toggle||
|Mirrorimageplayeridx|Toggle||
|Setupheader|Header||
|Modelpath|File||
|Proccessingmode|Menu||
|Gpu|Int||
|Orientation|Menu||
|Boodytrackingchopheader|Header||
|Activechopdata|Toggle||
|Maxplayers|Int||
|Relbonerotations|Toggle||
|Worldspace|Toggle||
|Transformheader|Header||
|Tpointsx|XYZ||
|Tpointsy|XYZ||
|Tpointsz|XYZ||
|Rpointsx|XYZ||
|Rpointsy|XYZ||
|Rpointsz|XYZ||
|Spointsx|XYZ||
|Spointsy|XYZ||
|Spointsz|XYZ||
|Scalepoints|Float||
|Ppointsx|XYZ||
|Ppointsy|XYZ||
|Ppointsz|XYZ||
|Boundingboxheader|Header||
|Active|Toggle||
|Tbbx|XYZ||
|Tbby|XYZ||
|Tbbz|XYZ||
|Rbbx|XYZ||
|Rbby|XYZ||
|Rbbz|XYZ||
|Sbbx|XYZ||
|Sbby|XYZ||
|Sbbz|XYZ||
|Pbbx|XYZ||
|Pbby|XYZ||
|Pbbz|XYZ||
|Scalebb|Float||