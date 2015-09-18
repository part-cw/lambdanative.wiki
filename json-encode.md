# [(json-encode obj)](../blob/master/modules/json/json.scm)

Returns a JSON string representation of the object

| Parameter |  Description |
|:--------:|-------------|
|obj|Object to be JSON encoded|


### Example
```
> (json-encode '(("test" . #t)))
"{\"test\":true}"
```

