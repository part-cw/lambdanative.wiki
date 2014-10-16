# [(string-suffix-ci? pattern str)](../blob/master/modules/ln_core/string.scm)
string-suffix-ci? returns true if the str ends with the pattern and false otherwise. This is a case insensitive version of [string-suffix?](string-suffix%3F).

|Parameter | Description |
|:--------:|-------------|
| pattern | The suffix string to look for at the end of str |
| str | Input string |

### Example
Example 1: Checking if a string ends with a suffix, case insensitive.

    > (define mystr "spo2_median")
    > (string-suffix? MEDIAN" mystr)
    #t
