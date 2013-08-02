# [(glgui-label-wrapped g x y w h label fnt color . bgcolor)](../blob/master/modules/ln_glgui/label.scm)
glgui-label-wrapped creates a wrapping Label widget from a string. It behaves just like glgui-label and takes the same parameters. The only difference is that this function wraps the text. It starts the text in the upper left corner and continues in rows if the string is longer, until the box is full.

|Parameter | Description |
|:--------:|-------------|
| g | The Graphical User Interface (GUI) belonging to this widget |
| x | The lower left corner along the x-axis in pixels |
| y | The lower left corner along the y-axis in pixels |
| w | The width of the element in pixels | 
| h | The height of the element in pixels | 
| label | The string for label |
| fnt | The font used to render the label string | 
| color | The widget color |
| _bgcolor_ | Optional: The widget background color |

### Example
Example 1: Create a label to be used in a popup box,which wraps the text at appropriate positions to nicely fit into a given window.

    (set! popup-text (glgui-label-wrapped gui:popup x (+ y 10) w (- h 25 12) "" ascii_16.fnt White))