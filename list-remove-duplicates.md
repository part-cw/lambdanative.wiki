# [(list-remove-duplicates lst)](../blob/master/modules/ln_core/list.scm)
list-remove-duplicates removes duplicate elements from a list.

|Parameter | Description |
|:--------:|-------------|
| lst | The list to be cleaned |

### Example
Example 1: Remove duplicates from a number list.

    > (define mylist '(1 2 3 4 2 3 5 6 7 8 0))
    > (list-remove-duplicates mylist)
    (1 2 3 4 5 6 7 8 0)


