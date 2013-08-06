# [(store->file store fname . params)](../blob/master/modules/ln_store/file.scm)
store->file saves store values to a file

|Parameter | Description |
|:--------:|-------------|
| name | Store name |
| fname | File name to store the store data to |
| params | Ids to store to file  |

### Example
Example 1: Make a store, add some values, save it to file, overwrite and display some values then reload the saved store values from file

    > (define store (make-store "mystore"))
    > (store-set! store "Color" "Blue")
    > (store->file store "./mystore.scm" "Color")
    > (store-ref store "Color")
    "Blue"
    > (store-set! store "Color" "Red")
    > (store-ref store "Color")
    "Red"
    > (file->store store "./mystore.scm")
    > (store-ref store "Color")
    "Blue"