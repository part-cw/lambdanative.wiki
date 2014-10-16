# [(scale lst k)](../blob/master/modules/ln_core/list-stats.scm)
scale scales a list by multiplying each element by a number.

|Parameter | Description |
|:--------:|-------------|
| lst | The list to be scaled |
| k | The scaling factor |

### Example
Example 1: Scale a list by 5

    > (scale '(1 2 3 4 5) 5)
    (5 10 15 20 25)
