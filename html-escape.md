# [(html-escape str)](../blob/master/modules/html/html.scm)

Escapes a string for HTML inclusion.

| Parameter |  Description |
|:--------:|-------------|
|str|String to be escaped|


### Example
```
> (html-escape "1<2")
"1&lt;2"
```

