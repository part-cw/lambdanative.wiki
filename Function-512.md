# [(rtaudio-start flag volume)](../blob/master/modules/ln_audio/rtaudio.scm)

This function starts the real-time audio subsystem. C-side real-time hooks must first be registered with the `rtaudio_register` function, see example below. The flag is passed to the initialization hook, and volume is used to initialize the sound output volume.

| Parameter | Description |
|--------|--------|
| flag | integer argument passed to initializer hook |
| volume | normalized output volume (0.0-1.0) |

### Example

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