# [(vector-diff lst)](../blob/master/modules/ln_core/vector.scm)
vector-diff returns a vector of differences of vector elements

Parameter | Description |
|:--------:|-------------|
| vec | Vector operated on |

### Example
Example 1: Calculate the differences of a vector

    > (vector-diff (vector 1 2 4 8 10 11))
    #(1 2 4 2 1)
