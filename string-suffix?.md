# [(string-suffix? pattern str)](../blob/master/modules/ln_core/string.scm)
string-suffix? returns true if the str ends with the pattern and false otherwise. This is case sensitive. For a case insensitive version, use [string-suffix-ci?](string-suffix-ci%3F).

|Parameter | Description |
|:--------:|-------------|
| pattern | The suffix string to look for at the end of str |
| str | Input string |

### Example
Example 1: Checking if a string ends with a suffix.

    > (define mystr "spo2_median")
    > (string-suffix? median" mystr)
    #t
