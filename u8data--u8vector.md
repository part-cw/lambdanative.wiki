# [(u8data->u8vector data)](../blob/master/modules/ln_core/u8data.scm)
u8data->u8vector converts an u8data to u8vector.

|Parameter | Description |
|:--------:|-------------|
| u | u8data to convert |

### Example
Example 1: Convert some data from u8vector to u8data back to u8vector

    > (define myu8vector (u8vector 1 2 3 4 5 6))
    > (define myu8data (u8vector->u8data myu8vector))
    > (define mynewu8vector (u8data->u8vector myu8data))
    > myu8vector
    #u8(1 2 3 4 5 6)
    > myu8data
    (0 . 6)
    > mynewu8vector
    #u8(1 2 3 4 5 6)
