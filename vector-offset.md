#[(vector-offset vec n)](../blob/master/modules/ln_core/vector.scm)
vector-offset offsets a vector by a value (adds a value to each vector element).

|Parameter | Description |
|:--------:|-------------|
| vec | Input vector |
| n | Offset |

### Example
Example 1: Show a few vector operations

    > (vector-sum (vector 1 2 3 4 5 6 7 8 9))
    45
    > (vector-product (vector 1 2 3 4 5))        
    120
    > (vector-scale (vector 1 2 3 4 5) 10)
    #(10 20 30 40 50)
    > (vector-offset (vector 1 2 3 4 5) 10)
    #(11 12 13 14 15)
    > (vector-mean (vector 1 2 3 4 5 6 7))
    4
