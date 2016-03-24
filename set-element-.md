# [(set-element? element set)](../blob/master/modules/sets/sets.scm)

Checks if the element is present in the set.

| Parameter |  Description |
|:--------:|-------------|
|element|Set element|
|set|Set|


### Example
```
> (define a (set-singleton 1 <))
> (set-element? 1 a)
#t
```

