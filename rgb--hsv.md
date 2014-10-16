# [(rgb->hsv rgb)](../blob/master/modules/ln_core/color.scm)
rgb->hsv converts a rbg list to hsv list (255 based)

|Parameter | Description |
|:--------:|-------------|
| rgb | List of colors (0-255 scale) |

### Example
Example1: Get Papayawhip hsv values

    > (define Papayawhip (color-rgb 255 239 213))
    > (rgb->hsv (list 255 239 213))
    (26. 42. 255)
