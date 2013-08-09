# Module: [ln_audio](../blob/master/modules/ln_audio)
The ln_audio module will play Waveform Audio File Format (wav) sound files. The internal wav file parser only understands single-chunk uncompressed pcm. The module also facilitates real-time full duplex audio to be used for VOIP or similar applications.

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
..
(audiofile-init)
(define mysound (audiofile-load "mysound")
(audiofile-play mysound)
..
```

Real-time audio example (plays 440Hz sine wave):

```
(c-declare  #<<end-of-c-declare
#include <math.h>
void rtaudio_register(void (*)(int), void (*)(float), void (*)(float*,float*));
void my_realtime_input(float v) { }  
void my_realtime_output(float *v1,float *v2) 
{ 
  static double t=0;
  *v1=*v2=(float)sin(2*M_PI*440.*t); 
  t+=1/8000.;
 }
end-of-c-declare
)
..
(c-initialize "rtaudio_register(0,my_realtime_input,my_realtime_output);")
..
(rtaudio-start 1 1.0)
..
```