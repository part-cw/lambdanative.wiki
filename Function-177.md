# [(unicode->utf8string src)](../blob/master/modules/ln_core/utf8string.scm)
unicode->utf8string converts a Unicode string to UTF8.

|Parameter | Description |
|:--------:|-------------|
| src | Unicode string operated on |

### Example
Example 1: Convert Sindhi UTF8 string for "Username" to Unicode string

    > (define str "استعمال ڪندڙ جو نالو")
    > (utf8string->unicode str)
    (1575 1587 1578 1593 1605 1575 1604 32 1706 1606 1583 1689 32 1580 1608 32 1606 1575 1604 1608)