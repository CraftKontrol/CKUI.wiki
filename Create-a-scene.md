# Create a scene
## Version 1.001
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Create a scene](https://github.com/CraftKontrol/CKUI/wiki/Create-a-scene)

A scene is one content of the project: its 3D objects, its lights and its parameters. Only the active scene cooks.
The scenes are in `/MainProject/ContentManager/Scenes`.

## 1. Copy the Template
1. Go to `/MainProject/ContentManager/Scenes`.
2. Copy and paste **Template**.
3. Rename the copy. Its name appears in the **Scene** menu.

> note: Template is linked to the file `Template.tox`. CKUI turns this link off in the copy, so your scene is never replaced by the Template.
> Before Content Manager 1.057, do it yourself: turn off **Enable External .tox** on the **Common** page of the copy. If not, your work is lost when the project opens again.

Do not work in Template itself: keep it clean for the next scenes.

## 2. Build the content
1. Choose your scene in the **Scene** menu, then press **Open Network**. The network of its *Content* opens.
2. Delete the test pattern, but keep the **Parameters** component.
3. Create your scene in *Content*:

| What | Where |
|------|-------|
|Objects (Geometry COMP)|In *Content*, their **Render** and **Display** flags must be on|
|Lights|Directly in *Content*, not inside another component|
|Materials, TOPs, CHOPs...|Anywhere in *Content*|
|Camera|Not in the scene: all the scenes use the camera of the [Rendering](https://github.com/CraftKontrol/CKUI/wiki/Rendering) module|

## 3. Add parameters
Right-click on **Parameters**, *Customize Component*, then add your parameters. They appear in the left part of the UI when the scene is active.

Read them from the network of *Content*:
```python
op('Parameters').par.Speed
```
- Keep the **Reset** parameter: it is linked to the Reset of the scene.
- **Mode** is only an example, you can delete it.
- The values are saved with the project, not in `config.json`.

## 4. Reset
**Reset** starts the scene from the beginning. CKUI presses it when the project starts, and each time the scene becomes active. You can also press it in the UI, or on the [remote page](https://github.com/CraftKontrol/CKUI/wiki/WebLogger).

It starts the timeline of the scene again (`local/time`). The timeline loops: its **End** parameter is the duration in frames.

To reset something else, a feedback or a simulation for example, add it in the `parexec1` DAT of your scene:
```python
def onPulse(par):
	if par.name == 'Reset':
		parent().StartTimeline()
		op('Content/feedback1').par.resetpulse.pulse()
	return
```

## 5. Use the sensors and the sound
Use these paths in a Select CHOP or a Select TOP. The name of the sensor is the one of your project, `Leap1` for example.

| Data | Path |
|------|------|
|Leap Motion, position of the hands|`op.Sensors.op('Leap1/OutPositions')`|
|Leap Motion, hand detected|`op.Sensors.op('Leap1/OutTracking')`|
|Leap Motion, fingers, pinch and grab|`op.Sensors.op('Leap1/OutHands')`|
|Touch screen, fingers|`op.Sensors.op('MultiTouch/out1')`|
|Arduino, values received|`op.Sensors.op('Serial1/out1')`|
|Kinect, color image|`op.Sensors.op('Kinect1/out_color')`|
|Kinect, point cloud|`op.Sensors.op('Kinect1/out_pointCloud')`|
|Kinect, skeletons|`op.Sensors.op('Kinect1/out_bodyTracking')`|
|Lidar, blobs|`op.Sensors.op('MultiLidarAreaBlob1/out1')`|
|Sound, spectrum|`op.Audio.op('StereoEngine/RobustAudioAnalysis/outSpectrum')`|
|Sound, beat|`op.Audio.op('StereoEngine/RobustAudioAnalysis/outBeat')`|
|Sound, kick, snare and hi-hats|`op.Audio.op('StereoEngine/RobustAudioAnalysis/outRythm')`|

The sound data need **Analyse** on in the [Stereo Engine](https://github.com/CraftKontrol/CKUI/wiki/Stereo-Engine).

## 6. Good to know
- A scene that is not active does not cook at all. Do not use it to compute something for another scene.
- With a **Transition Time** (State Machine), the previous scene cooks until the end of the fade: the two scenes run at the same time.
- Do not put the tag `CKUI_Analyse` on your scene: it is for the analysis scenes of the [Sensors](https://github.com/CraftKontrol/CKUI/wiki/Sensors).
- Write in the Logger with `op.Logger.Info(me, "...")`.

## Check your scene
1. Choose another scene, then yours again: it starts from the beginning.
2. Open the **System** tab: the frame rate stays stable.
3. Read the Logger: no error.
4. Save, close and open the project again: your content is still there.

## Troubleshooting
| Problem | What to do |
|---------|------------|
|The scene is black|Check the Render and Display flags, the lights, and that the objects are in front of the camera|
|The scene is not in the menu|It must be directly in `ContentManager/Scenes`|
|The parameters are not in the UI|The component must be named `Parameters`, directly in *Content*|
|The scene is the Template again after a restart|The Content Manager is older than 1.057, see step 1. The last versions of the project are in its *Backup* folder|
