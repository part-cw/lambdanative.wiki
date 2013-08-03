# [(audiofile-init)](../blob/master/modules/ln_audio/audiofile.scm)
audiofile-init initializes the audio subsystem

### Example
Example from [apps/uSquish/main.scm](../blob/master/apps/uSquish/main.scm) to play sounds/win.wav

    (audiofile-init)
    (set! sound-win (audiofile-load "win"))
    (audiofile-play sound-win)