# [(color-fade c f)](../blob/master/modules/ln_core/color.scm)
color-fade applies transparency to a color

|Parameter | Description |
|:--------:|-------------|
| c | The starting color |
| f | The weight of the fading (0: transparent, 1: opaque) |

### Example
Example 1: Make a semi-transparent Red color and check its transparency

    > (color-alpha (color-fade Red 0.5))
    127
