# [(glgui-trace-slider g x y w h trace color popup-fnt . lim)](../blob/master/modules/ln_glgui/trace.scm)
glgui-trace-slider is a special version of [(glgui-trace g x y w h trace color . lim)](Function-333) that creates a widget that plots waveform data. A value can be read from the graph by pointing to it. If the value is to be shown on the screen fnt needs to be set, otherwise it can be set to #f.

|Parameter | Description |
|:--------:|-------------|
| g | Graphical User Interface (GUI) for this widget |
| x | Lower left corner along the x-axis in pixels |
| y | Lower left corner along the y-axis in pixels |
| w | Width of the element in pixels |
| h | Height of the element in pixels |
| trace | The data of the waveform to be traced |
| color | The waveform color |
| popup-fnt | Font for the value callout string |
| _lim_ | Optional: 'limfnt specifies the character-encoding scheme of waveform graph, 'limcol specifies the font color, and 'limscale is used to scale the numbers |

### Example
Example 1: Create a waveform widget called trace. trace has predefined width of glgui-width and height of 100 at x=0 and y=50. trace-data specifies the trace data.

    (set! trace-data (make-gltrace (glgui-width-get) 100 GLTRACE_SHIFT 0 100 0 100))
    (let loop ((i 0))
      (if (fx< i 300)
      (begin (gltrace-add trace-data (+ 50 (* 50 (sin (* 2 3.141526 (/ i 120)))))) (loop (fx+ i 1)))
    ))
    (set! trace (glgui-trace-slider gui 0 50 (glgui-width-get) 100 trace-data White ascii_16.fnt))