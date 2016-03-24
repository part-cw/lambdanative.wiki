# [(set-singleton e operator)](../blob/master/modules/sets/sets.scm)

Creates a set with a single element and the specified less operator.

| Parameter |  Description |
|:--------:|-------------|
|e|Element|
|operator|less operator|


### Example
```
> (define a (set-singleton "H" string<?))
> (set->list a)
("H")
```

