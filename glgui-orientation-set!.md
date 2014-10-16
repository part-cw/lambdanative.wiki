# [(glgui-orientation-set! o)](../blob/master/modules/ln_glgui/glgui.scm)
glgui-orientation-set sets the GUI orientation. The orientation options are GUI_PORTRAIT, GUI_LANDSCAPE, GUI_SEASCAPE, and GUI_UPSIDEDOWN. It changes the behaviour of (glgui-width-get) and (glgui-width-get) to work appropriately in each given orientation.

|Parameter | Description |
|:--------:|-------------|
| o | The orientation to set, e.g. GUI_PORTRAIT |

### Example
Example from [apps/uSquish/main.scm](../blob/master/apps/uSquish/main.scm)

    (make-window 320 480)
    (glgui-orientation-set! GUI_PORTRAIT)
    (set! gui (make-glgui))
    (glgui-pixmap gui 0 0 landscape.img (+ (glgui-width-get) 1) (+ (glgui-width-get) 1))
