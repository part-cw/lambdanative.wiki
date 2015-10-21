# [(random-coprime n)](../blob/master/modules/prime/prime.scm)

Returns a random integer less than the argument, and relatively prime to it.

| Parameter |  Description |
|:--------:|-------------|
|n|integer|


### Example
```
> (random-coprime 9)
8
> (coprime? 8 9)
#t
```

