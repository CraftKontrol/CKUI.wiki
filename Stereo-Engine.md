# CKLib UI StereoEngine Module
## Version 1.003
### Author: Arnaud Cassone © Artcraft Visuals

This component is designed to handle stereo audio input and output within TouchDesigner.
It utilizes a TD Engine component to run the stereo audio engine in a separate thread.
The threaded approach helps to ensure smooth audio playback.

The StereoEngine module provides a comprehensive interface for audio analysis, levelling and mixing.
It includes parameters for selecting audio drivers and device, and fine tuning audio frequency bands.

It comes with a beat detection based on tap tempo, allowing synchronization of audio effects with any beats.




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