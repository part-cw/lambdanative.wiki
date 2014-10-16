# [(glgui-chat g x y w h dh lst fnt cb)](../blob/master/modules/ln_glgui/chat.scm)
glgui-chat adds a chat dialog (list) to the screen.

|Parameter | Description |
|:--------:|-------------|
| g | Graphical User Interface (GUI) for this widget |
| x | Lower left corner along the x-axis in pixels |
| y | Lower left corner along the y-axis in pixels |
| w | Width of the element in pixels |
| h | Height of the element in pixels |
| dh | The line element height for timestamps and minimal row height for text |
| lst | The chat list of lists [timestamp, name, string, send/received] |
| fnt | The font used to render all strings |
| cb | The callback function when an element is clicked |

### Example
Example 1: Place a chat dialog the middle of the screen, and fill it with some text. Can be copied into DemoHelloWorld as is.

    (glgui-chat gui 0 (/ (glgui-height-get) 4) (glgui-width-get) (/ (glgui-height-get) 2) 16 
      (list (list (- ##now 1000) "A" "Once upon a time there was a blue dinosaur." 1)
      (list (- ##now 2200) "B" "Hope this will be interesting ..." 0)
      (list (- ##now 2300) "B" "Okay." 0)
      (list (- ##now 2500) "A" "Shell I tell you a story" 1)
      (list (- ##now 2500) "B" "I am really bored right now" 0)
      (list (- ##now 3000) "B" "The red fox jumps over the lazy dog." 0))    
      ascii_18.fnt #f)
