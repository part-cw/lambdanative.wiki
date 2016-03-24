# [(set? s)](../blob/master/modules/sets/sets.scm)

Returns #t if argument is a set.

| Parameter |  Description |
|:--------:|-------------|
|s|Set|


### Example
```
> (set? 1)
#f
> (set? (set-singleton 1 <))
#t
```

