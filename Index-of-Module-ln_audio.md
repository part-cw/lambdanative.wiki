# Module: [ln_audio](../blob/master/modules/ln_audio)
The ln_audio module will play Waveform Audio File Format (wav) sound files. The internal wav file parser only understands single-chunk uncompressed pcm. The module also facilitates real-time full duplex audio to be used for VOIP or similar applications.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(audiofile-init)](Function-464) | Initializes the audio file playback subsystem |
| [(audiofile-load name)](Function-29) | Load a sound file (no extension) and return the corresponding id |
| [(audiofile-play id)](Function-30) | Play a sound file with the given id |
| [(audiofile-forceplay id)](Function-31) | Play a sound file with the given id even if volume is set to zero. |
| [(rtaudio-start flag volume)](Function 512)| Starts the real-time audio subsystem |
| [(rtaudio-stop)](Function 511)| Stops the real-time audio subsystem |


