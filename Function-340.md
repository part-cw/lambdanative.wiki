# [(make-glgui . offset)](../blob/master/modules/ln_glgui/widget.scm)
make-glgui creates GUI object to add widgets

|Parameter | Description |
|:--------:|-------------|
| _offset_ | Optional: The first value specifies the lower left corner along the x-axis in pixels, the second value specifies the lower left corner along the y-axis in pixels |

### Example
Example1: The most common way a gui is made in LambdaNative apps

    (set! gui (make-glgui))