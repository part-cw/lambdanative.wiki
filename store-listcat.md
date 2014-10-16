# [(store-listcat store category)](../blob/master/modules/ln_store/data.scm)
store-listcat returns a list of all elements in a category

|Parameter | Description |
|:--------:|-------------|
| store | The store name |
| category | Category, for which values are retrieved |

### Example
Example 1: Create a store, set some values, clear some values and show that it is indeed cleared

    > (define store (make-store "main"))
    > (store-set! store "HR" 78 "vitals")        
    > (store-set! store "SpO2" 100 "vitals")        
    > (store-set! store "NIBPs" 120 "vitals")        
    > (store-set! store "NIBPd" 80 "vitals")   
    > (store-listcat store "vitals")
    (("HR" 78) ("SpO2" 100) ("NIBPs" 120) ("NIBPd" 80))
    > (store-clear! store (list "NIBPs" "NIBPd"))     
    > (store-listcat store "vitals")
    (("HR" 78) ("SpO2" 100))

