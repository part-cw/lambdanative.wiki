# [(set-empty operator)](../blob/master/modules/sets/sets.scm)

Creates an empty set with the specified operator.

| Parameter |  Description |
|:--------:|-------------|
|operator|Set less operator|


### Example
```
> (define a (set-empty <))
> (set? a)
#t
> (set-empty? a)
#t
```

