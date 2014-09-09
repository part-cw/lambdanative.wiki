# [(string-prefix-ci? pattern str)](../blob/master/modules/ln_core/string.scm)
string-prefix-ci? returns true if the str begins with the pattern and false otherwise. This is a case insensitive version of [(string-prefix?)](string-prefix-%3F)

|Parameter | Description |
|:--------:|-------------|
| pattern | The prefix string to look for at the start of str |
| str | Input string |

### Example
Example 1: Checking if a string begins with a prefix, case insensitive.

    > (define mystr "VAR_X")
    > (string-prefix? "var" mystr)
    #t