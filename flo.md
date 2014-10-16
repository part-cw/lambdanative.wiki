# [(flo n)](../blob/master/modules/ln_core/flofix.scm)
flo changes a number to a floating point value. This function is used throughout to prevent exactness errors!

|Parameter | Description |
|:--------:|-------------|
| n | Number to be converted |

### Example
Example 1: Convert some numbers using fix.

    > (flo 23)   
    23.
    > (flo 3)
    3
    > (flo 1.99)
    1.99
