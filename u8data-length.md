# [(u8data-length data)](../blob/master/modules/ln_core/u8data.scm)
u8data-length returns a u8data length.

|Parameter | Description |
|:--------:|-------------|
| data | u8data to operated on |

### Example
Example 1: 

    > (define mydata (u8vector->u8data (u8vector 0 1 2 3 4 5)))
    > (u8data-length mydata)
    6
