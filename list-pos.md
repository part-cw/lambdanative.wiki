# [(list-pos lst element)](../blob/master/modules/ln_core/list.scm)
list-pos determines the position of the first instance of an element in a list

|Parameter | Description |
|:--------:|-------------|
| lst | The list to be searched |
| element | The element to be found |

### Example
Example 1: Find the element "dog" in a list of animal names.

   > (list-pos '("cat" "cow" "pig" "dog" "horse" "squirrel") "dog") 
   3
