# CKLib UI Stereo Engine Module
## Version 1.003
### Author: Arnaud Cassone © Artcraft Visuals

This component is designed to handle stereo audio input and output within TouchDesigner.
It utilizes a TD Engine component to run the stereo audio engine in a separate thread.
The threaded approach helps to ensure smooth audio playback.

<img width="810" height="483" alt="image" src="https://github.com/user-attachments/assets/209d79ce-b4c5-4580-8a0c-1fb5ac13cd5d" />

It includes parameters for selecting audio drivers and devices for both microphone and line-in inputs, as well as audio file playback.

<img width="347" height="405" alt="image" src="https://github.com/user-attachments/assets/6976ecfb-3213-44eb-a75e-482c07fd01c1" />

The StereoEngine module provides a comprehensive interface for audio analysis, levelling and mixing, and fine tuning audio frequency bands.

<img width="431" height="410" alt="image" src="https://github.com/user-attachments/assets/510dd9bb-9026-4ea1-8b8c-85cd74bb35b6" />

It comes with a beat detection based on tap tempo, allowing synchronization of audio effects with any beats.

<img width="433" height="194" alt="image" src="https://github.com/user-attachments/assets/41f2acec-fec8-4807-8a8c-46349cc631a4" />

It provides real-time audio analysis visualisations, like frequencies, volume levels, phase etc...

<img width="308" height="405" alt="image" src="https://github.com/user-attachments/assets/dd5ca4c2-be26-412b-ada4-5107065daa39" />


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
|Active|Toggle| Activates / deactivates the audio output|
|Driver3|Menu| The output audio driver selection menu|
|Device3|Menu| The output audio device selection menu|
|Rythm|| The rhythm detection panel|
|Autodetect|Toggle| Enables or disables automatic rhythm detection|
|Lowbandhz|Float| Sets the low frequency band cutoff in Hz|
|Midbandhz|Float| Sets the mid frequency band cutoff in Hz|
|Highbandhz|Float| Sets the high frequency band cutoff in Hz|