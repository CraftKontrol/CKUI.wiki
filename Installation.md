# CKUI Installation
## Version 1.001
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Installation](https://github.com/CraftKontrol/CKUI/wiki/Installation)

This page is for the technician who installs a CKUI project in a venue. Follow the steps in order.

## 1. Before you start
You need:
- the project folder, with the project file (`.toe`) and its `config.json`,
- the computer, its screens or projectors, and their cables,
- the sensors of the project, and the sound system,
- a phone on the same network, for the remote control (optional).

## 2. Prepare the computer
1. Install the latest driver of the graphics card.
2. In the NVIDIA Control Panel, *Manage 3D settings*:
   - *Power management mode*: **Prefer maximum performance**
   - *Background Application Max Frame Rate*: **Off**
3. Connect **all** the screens and projectors and turn them on, then set their resolution and position in Windows.
4. Install the driver of the sensors, if they need one:

| Sensor | What to install |
|--------|-----------------|
|[Kinect Azure](https://github.com/CraftKontrol/CKUI/wiki/Kinect-Azure)|Nothing|
|[Leap Motion](https://github.com/CraftKontrol/CKUI/wiki/Leap-Motion)|The Leap Motion driver|
|[Touch screen](https://github.com/CraftKontrol/CKUI/wiki/Multi-Touch)|Usually nothing. With several screens, press **Set Touch Screen** in the Sensors tab to tell Windows which one is the touch screen|
|[Arduino, ESP32](https://github.com/CraftKontrol/CKUI/wiki/Serial)|Bluetooth: add the device in the Bluetooth settings of Windows. USB: nothing for most boards|
|[Lidar](https://github.com/CraftKontrol/CKUI/wiki/MultiLidarAreaBlob)|Nothing. The network card of the computer must be in the same IP range as the lidar|

> note: the power plan, the sleep mode and the screen saver are set by the [Project Manager](https://github.com/CraftKontrol/CKUI/wiki/ProjectManager) when the project starts.

## 3. Copy the project
1. Copy the whole project folder on a local disk of the computer. Do not run it from a USB key or a network drive.
2. Check that `config.json` is next to the `.toe` file. It contains the settings of the project.
3. Open the `.toe` file.

The *Libraries* folder of the Project Manager can be missing: it is normal on an exhibition computer.
> note: `config.json` can contain a password and a server token. Do not publish it.

## 4. Read the startup test
The project tests itself 15 seconds after the start. The test takes 10 seconds. The result is at the bottom of the **System** tab:
- green: OK,
- orange: check it, the show can run,
- red: fix it before the show. A message also opens on the screen.

On a new computer, some lines are often orange or red: the next steps fix them. The meaning of each line is in [System](https://github.com/CraftKontrol/CKUI/wiki/System).

## 5. Set the screens
1. Open the **Output** tab.
2. For each output, choose the **Monitor**. The first one is 0.
3. Turn **Open** on. The image appears on the screen.
4. To fit the image to a surface, press **Edit Corners**, then turn **Mapping** on. See [Output](https://github.com/CraftKontrol/CKUI/wiki/Output).

## 6. Set the sensors and the sound
1. Open the **Sensors** tab, and choose a sensor.
2. Turn it on, and enter its address if it has one.
3. To calibrate it, choose its analysis scene in the **Scene** menu on the left:

| Sensor | Scene |
|--------|-------|
|Kinect Azure|AnalysePointCloud|
|Leap Motion|AnalyseLeap|
|Touch screen|AnalyseTouch|
|Lidar|AnalyseLidar|

4. Open the **Audio** tab, then choose the output **Driver** and **Device**, turn **Active** on, and set the **Volume**.
5. Choose the scene of the show again.

If a sensor is lost, its name is shown at the top left of the UI.

## 7. Save the settings of the venue
1. In the left part of the UI, press **Open Config**.
2. In the **Auto Load** column, select each module that you changed: Output, StereoEngine, the sensors...
3. Press **Save Config**. The settings are written in `config.json`.
4. Save the project with **Ctrl + S**. The active scene and the settings of the scenes are saved only in the project.

Keep a copy of `config.json`: it contains the settings of this venue.

## 8. Start the show
1. Check that the output is open, and that the startup test has no red line. **Run startup test** runs it again.
2. Open the **Perform** tab, and press the **Perform** button. The mouse is hidden and locked on the output.
3. Press **F5** to come back to the UI.

Then restart the computer, open the project, and check that everything starts again without your help: scene, outputs, sensors and sound.

## 9. Remote control
The address is `http://IP-address:10980`, for example `http://192.168.1.100:10980`. The IP address is shown in the Project Manager.

From a phone, you can change the scene, set the volume, open the outputs and start the Perform mode. This needs the password of the project. See [WebLogger](https://github.com/CraftKontrol/CKUI/wiki/WebLogger).

## Troubleshooting
| Problem | What to do |
|---------|------------|
|An output does not open|Check the **Monitor** number, and that the screen is on and seen by Windows|
|The image is on the wrong screen|Change **Monitor**, then save the config|
|The Perform button does nothing|Open the output first|
|The mouse is locked|Press **F5**|
|A sensor sends no data|Check its power and its cable, then turn it off and on in the Sensors tab|
|No sound|Check the output **Device**, **Active** and **Volume** of the Audio tab, then the volume of Windows|
|The image is slow|Close the **System** tab and the other programs, then read the frame rate in the startup test|
|The settings are lost after a restart|Select the module in **Auto Load**, then press **Save Config**|
|The remote page does not open|The phone must be on the same network. Allow TouchDesigner in the Windows firewall|
|Another problem|Send the last file of the **Logs** folder, next to the project|
