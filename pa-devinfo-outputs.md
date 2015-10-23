# [(pa-devinfo-outputs devno)](../blob/master/modules/portaudio/portaudio.scm)

Returns the number of output channels for the audio device with the given integer id.

| Parameter |  Description |
|:--------:|-------------|
|devno|integer id|


### Example
```
> (pa-devinfo-name 1)  
"Built-in Output"
> (pa-devinfo-outputs 1)
2
```

