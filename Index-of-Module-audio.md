# Module: [audio](../blob/master/modules/audio)
The audio module will play Waveform Audio File Format (wav) and OGG sound files. The internal wav file parser only understands single-chunk uncompressed 16 bit pcm at 44100Hz. 

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(audiofile-init)](audiofile-init) | Initializes the audio file playback subsystem |
| [(audiofile-load name)](audiofile-load) | Load a sound file (no extension) and return the corresponding id |
| [(audiofile-play id)](audiofile-play) | Play a sound file with the given id |
| [(audiofile-forceplay id)](audiofile-forceplay) | Play a sound file with the given id even if volume is set to zero. |
| [(audiofile-loop id)](audiofile-loop) | Play a sound file in a loop with the given id |
| [(audiofile-start)](audiofile-start) | Restarts the audio file playback subsystem. |
| [(audiofile-stop)](audiofile-stop) | Stops the audio file playback subsystem. |
| [(audiofile-getvolume)](audiofile-getvolume) | Returns the current volume of the audio file playback subsystem. |


