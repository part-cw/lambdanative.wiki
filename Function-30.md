# [(audiofile-play id)](../blob/master/modules/ln_audio/audiofile.scm)
audiofile-play plays a sound file with the given id, which must be a value returned from audiofile-load.

|Parameter | Description |
|:--------:|-------------|
| id | id returned by (audiofile-load file) |

### Example
Example from [apps/uSquish/main.scm](../blob/master/apps/uSquish/main.scm) to play sounds/win.wav

    (audiofile-init)
    (set! sound-win (audiofile-load "win"))
    (audiofile-play sound-win)

