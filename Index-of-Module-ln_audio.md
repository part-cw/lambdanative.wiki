# Module: [ln_audio](../blob/master/modules/ln_audio)
The ln_audio module will play Waveform Audio File Format (wav) sound files on various platforms

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(audiofile-init)](Function-464) | Initializes the audio file playback subsystem |
| [(audiofile-load name)](Function-29) | Load a sound file (no extension) and return the corresponding id |
| [(audiofile-play id)](Function-30) | Play a sound file with the given id |
| [(audiofile-forceplay id)](Function-31) | Play a sound file with the given id even if volume is set to zero. |
| [(rtaudio-start flag volume)](Function)| Starts the real-time audio subsystem |
| [(rtaudio-stop)](Function)| Stops the real-time audio subsystem |

### Examples

File playback (assumes audio file "mysound.wav" in application `./sounds` subdirectory):

```
> (audiofile-init)
> (define mysound (audiofile-load "mysound")
> (audiofile-play mysound)
```
