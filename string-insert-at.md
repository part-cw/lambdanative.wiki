# [(string-insert-at str s i)](../blob/master/modules/ln_core/string.scm)
string-insert-at inserts the string `s` into the string `str` at index `i`.

|Parameter | Description |
|:--------:|-------------|
| str | String to be inserted into (note that this does not mutate `str` itself, but rather creates a new string). |
| s | String to insert. |
| i | Index at which to insert `s` into `str`. Note that `0 <= i <= (string-length str)` must be true or an exception will be thrown. |

### Example
Example 1: Insert a space into a string.

    > (string-insert-at "LoremIpsum" " " 5)
    "Lorem Ipsum"
