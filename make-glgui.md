# [(make-glgui . offset)](../blob/master/modules/ln_glgui/widget.scm)
make-glgui creates GUI object to add widgets

|Parameter | Description |
|:--------:|-------------|
| _offset_ | Optional: The first value specifies the lower left corner along the x-axis in pixels, the second value specifies the lower left corner along the y-axis in pixels |

### Example
Example1: The most common way a gui is made in LambdaNative apps

    (set! gui (make-glgui))

Example 2: Make a gui where the reference coordinates start at global x=60 and y=20;

    (set! gui (make-glgui 60 40))
