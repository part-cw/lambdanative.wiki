# [(u8vector-crc16-ccitt v)](../blob/master/modules/ln_core/u8vector-crcs.scm)
u8vector-crc16-ccitt returns a CCITT 16bit cyclic redundancy check sum.

|Parameter | Description |
|:--------:|-------------|
| v | u8vector |

### Example
Example 1: Run CCITT 16 bit checksum on a u8vector

    > (define vec (string->u8vector "123456789"))
    > (u8vector-crc16-ccitt vec)
    10673
    > (number->string (u8vector-crc16-ccitt vec) 16)
    "29b1"
