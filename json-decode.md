# [(json-decode str)](../blob/master/modules/json/json.scm)

Decodes a JSON string into list representation.

| Parameter |  Description |
|:--------:|-------------|
|str|String to be decoded|


### Example
```
> (json-decode "{ \"test\": true }")
(("test" . #t))
```

