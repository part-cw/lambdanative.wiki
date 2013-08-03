# [(glgui-button-string g x y w h str fnt callback . icon)](../blob/master/modules/ln_glgui/button.scm)
glgui-button-string creates a button with a string label. It supports the generation of a toggle button by specifying a list of strings.

|Parameter | Description |
|:--------:|-------------|
| g | Graphical User Interface (GUI) for this widget |
| x | Lower left corner along the x-axis in pixels |
| y | Lower left corner along the y-axis in pixels |
| w | Width of the element in pixels |
| h | Height of the element in pixels |
| str | String or a list of strings to use as labels of a toggle button. |
| fnt | Font to be render the string in |
| callback | Function to be called if button is pressed |
| _icon_ | Optional: Image texture to use as an icon to the left of the string label. This can also be a list of icons which will be used with a toggle button. |

### Example
Example from [apps/DemoHelloWorld/main.scm](../blob/master/apps/DemoHelloWorld/main.scm), 

    (define (button-callback g w t x y)
      (let ((oldcolor (glgui-widget-get g w 'color)))
        (if ahooga (audiofile-play ahooga))
        (glgui-widget-set! g w 'color (if (= oldcolor White) Red White))
      )
    )
    (glgui-button-string gui bx by bw bh "Me too!!!" ascii_18.fnt button-callback)