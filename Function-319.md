# [(glgui-list g x y w h dh lst cb . kcb)](../blob/master/modules/ln_glgui/list.scm)
glgui-list creates a list containing elements composed of other widgets This widget has a callback procedure and an optional keyboard callback procedure.

|Parameter | Description |
|:--------:|-------------|
| g | The Graphical User Interface (GUI) belonging to this widget |
| x | The lower left corner along the x-axis in pixels |
| y | The lower left corner along the y-axis in pixels |
| w | The width of the element in pixels | 
| h | The height of the element in pixels | 
| dh | The height of line for each element in list (Delta Height) |
| lst | The list of elements to be shown |
| cb | The callback procedure to be run if clicked |
| _kcb_ | Optional: specifies an keyboard callback procedure |

### Example
Example 1: Make a list of numbers from 0 to 10 that if clicked display their value on the console.
    
    (define (numeric-callback g wgt t x y)
      (display (fix (glgui-widget-get g wgt 'current))))
    (define (numeric-list-element num)
      (lambda (g wgt x y w h s)
        (glgui:draw-text-left (+ x 13) (+ y 3) 50 24 (number->string num) ascii_24.fnt White)
      ))
    (define (build-list)
      (let loop ((i 0) (result (list)))
        (if (fx= i 10) result
          (loop (+ i 1)(append result (list (numeric-list-element i))))
        )))
    (glgui-list gui 0 0 (glgui-width-get) (glgui-height-get) 25 (build-list) numeric-callback)