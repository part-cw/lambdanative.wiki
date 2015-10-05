# [(xml->sxml data)](../blob/master/modules/xml/xml.scm)

Parses XML data in a string or u8vector, and returns an sxml data structure.

| Parameter |  Description |
|:--------:|-------------|
|data|string or u8vector to be parsed|


### Example
```
> (xml->sxml "<a>test</a>")  
(a "test")
```

