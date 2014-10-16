# [(store-raw-append store id data)](../blob/master/modules/ln_store/raw.scm)
store-raw-append appends raw binary data to the data store buffer.

|Parameter | Description |
|:--------:|-------------|
| store | Store name |
| id | Key of raw data |
| data | u8vector data to be added to the id buffer |

### Example
Example 1: Add some raw data to the "RAWPULSEOX" raw data store.

    (define store (make-store "main"))
    (define newv (u8vector 127 0 127 0 127 0 126 0))
    (store-raw-append store "RAWPULSEOX" newv)
