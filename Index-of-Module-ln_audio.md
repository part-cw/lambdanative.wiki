# Module: [ln_audio](../blob/master/modules/ln_audio)
The ln_audio module will play Waveform Audio File Format (wav) sound files. The internal wav file parser only understands single-chunk uncompressed pcm. The module also facilitates real-time full duplex audio to be used for VOIP or similar applications.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(audiofile-init)](Function-464) | Initializes the audio file playback subsystem |
| [(audiofile-load name)](Function-29) | Load a sound file (no extension) and return the corresponding id |
| [(audiofile-play id)](Function-30) | Play a sound file with the given id |
| [(audiofile-forceplay id)](Function-31) | Play a sound file with the given id even if volume is set to zero. |
| [(rtaudio-start flag volume)](Function 510)| Starts the real-time audio subsystem |
| [(rtaudio-stop)](Function 511)| Stops the real-time audio subsystem |

### Examples

File playback (assumes audio file "mysound.wav" in application `./sounds` subdirectory):

```
..
(audiofile-init)
(define mysound (audiofile-load "mysound")
(audiofile-play mysound)
..
```

Real-time audio example (straight echo of input to output):

```
(c-declare  #<<end-of-c-declare
void rtaudio_register(void (*)(int), void (*)(float), void (*)(float*,float*));
float buffer;
void my_realtime_init(int flag) { buffer=0; }  
void my_realtime_input(float v) { buffer=v; }  
void my_realtime_output(float *v1,float *v2) { *v1=*v2=buffer; } 
end-of-c-declare
)
..
(c-initialize "rtaudio_register(my_realtime_init,my_realtime_input,my_realtime_output);")
..
(rtaudio-start 1 1.0)
..
```