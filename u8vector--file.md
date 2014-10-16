# [(u8vector->file u8v filename)](../blob/master/modules/ln_core/u8vector.scm)
u8vector->file writes a u8vector to a file.

|Parameter | Description |
|:--------:|-------------|
| u8v | u8vector to be written |
| filename | Name of output file |

### Example
Example 1: Write a binary file

    > (define v '#u8(72 101 108 108 111 32 87 111 114 108 100 33))
    > (u8vector->file v "helloworld.bin") 
