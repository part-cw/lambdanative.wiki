# [(set-empty? s)](../blob/master/modules/sets/sets.scm)

Check if a set is empty.

| Parameter |  Description |
|:--------:|-------------|
|s|Set|


### Example
```
> (define a (set-singleton 1 <))
> (set! a (set-remove 1 a))
> (set-empty? a)
#t
```

