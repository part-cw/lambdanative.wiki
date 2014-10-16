# [(string-mapconcat sequence separator . proc)](../blob/master/modules/ln_core/string.scm)
string-mapconcat returns a string concatenating the sequence after applying the optional procedure and separating the elements by separator.

|Parameter | Description |
|:--------:|-------------|
| sequence | The input list, vector, or string to operate on |
| separator | The separator character to introduce |
| _proc_ | Optional: The procedure to apply to the sequence |

### Example
Example 1: As used in [/modules/ln_core/string.scm](../blob/master/modules/ln_core/ipaddr.scm)

    (if addr (string-mapconcat (u8vector->list addr) "." number->string) #f))
