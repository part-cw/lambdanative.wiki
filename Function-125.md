# [(string-index str a-char cmp)](../blob/master/modules/ln_core/string.scm)
string-index return the index of the first occurrence of char in str.

|Parameter | Description |
|:--------:|-------------|
| str | Input string |
| a-char | The character searched for |
| cmp | The comparison operator |

### Example
Example 1: Find position of "(" bracket in a string.

    > (define str "[(a,v,b)]")
    > (string-index str #\( char=?)