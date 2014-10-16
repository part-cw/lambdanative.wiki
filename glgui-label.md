# [(glgui-label g x y w h label fnt color . bgcolor)](../blob/master/modules/ln_glgui/label.scm)
glgui-label create a Label widget from a string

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
Example1: Create a cyan colored label that says "100".  The widget should have the following specification x=10, x=25, w=40, h=60. It requires a numerics font libary in size 64 to work.

    (glgui-label mygui 10 25 40 60 "100" num64.fnt Cyan)
