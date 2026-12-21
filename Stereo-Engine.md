# CKLib UI Stereo Engine Module
## Version 1.007
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Audio](https://github.com/CraftKontrol/CKUI/wiki/Audio) > [Stereo Engine](https://github.com/CraftKontrol/CKUI/wiki/Stereo-Engine)


This component is designed to handle stereo audio input and output within TouchDesigner.
* It utilizes a TD Engine component to run the stereo audio engine in a separate thread.
* The threaded approach helps to ensure smooth audio playback.
* It displays audio levels, frequency analysis, and beat detection in real-time.

<img width="810" height="483" alt="image" src="https://github.com/user-attachments/assets/209d79ce-b4c5-4580-8a0c-1fb5ac13cd5d" />
<br/><br/>

It provides parameters for selecting audio drivers and devices for:
- microphone
- line-in inputs 
- audio file playback
- Output device

<img width="347" height="405" alt="image" src="https://github.com/user-attachments/assets/6976ecfb-3213-44eb-a75e-482c07fd01c1" />
<br/><br/>

The StereoEngine module gives a mixing interface to combine audio and manage output levels.
    
<img width="431" height="410" alt="image" src="https://github.com/user-attachments/assets/510dd9bb-9026-4ea1-8b8c-85cd74bb35b6" />
<br/><br/>

The Beat Detection module is based on two systems:
- Tap Tempo Detection: allows manual tapping of the tempo to set the BPM.
- Automatic Rhythm Detection: analyzes the audio input onto three frequency bands (low, mid, high) to detect beats.

<img width="433" height="194" alt="image" src="https://github.com/user-attachments/assets/41f2acec-fec8-4807-8a8c-46349cc631a4" />
<br/><br/>

There is various real-time audio analysis visualisations, like frequencies, volume levels, phase etc...
> note: Showing the audio analysis visualisations may impact performances.


<img width="308" height="405" alt="image" src="https://github.com/user-attachments/assets/dd5ca4c2-be26-412b-ada4-5107065daa39" />
<br/><br/>


## Troubleshooting
- If the frame rate is low, turn off **Analyse** (Rythm panel) when no scene uses the spectrum or the rhythm.
- Make sure to select the correct audio drivers and devices in the parameters.
- If you experience audio glitches or dropouts, try increasing the buffer size in the audio driver settings.
- Ensure that no other applications are using the same audio devices simultaneously, as this can cause conflicts

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Micro||The microphone devices panel|
|Driver|Menu| The audio driver selection menu|
|Device|Menu| The audio device selection menu|
|Line|| The line in panel|
|Driver2|Menu| The secondary audio driver selection menu|
|Device2|Menu| The secondary audio device selection menu|
|File|| The audio file input panel|
|Info|Str|Provides information about the current playback|
|Play|Toggle| Play / Stop button|
|Audiofile|File|Allows selection of an audio file for playback|
|Output|| The audio output panel|
|Volume|Float| Master volume in dB: 0 = original level, -60 = silence. Saved in config.json|
|Active|Toggle| Activates / deactivates the audio output|
|Driver3|Menu| The output audio driver selection menu|
|Device3|Menu| The output audio device selection menu|
|Rythm|| The rhythm detection panel|
|Analyse|Toggle| Spectrum and rhythm detection. Off: the values stay at 0, the sound continues|
|Autodetect|Toggle| Enables or disables automatic rhythm detection|
|Lowbandhz|Float| Sets the low frequency band cutoff in Hz|
|Midbandhz|Float| Sets the mid frequency band cutoff in Hz|
|Highbandhz|Float| Sets the high frequency band cutoff in Hz|
