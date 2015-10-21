# [(prime-above n . limit)](../blob/master/modules/prime/prime.scm)

Returns the first prime greater than or equal to argument. If the optional limit is given, returns `#f` if no primes exists below it.

| Parameter |  Description |
|:--------:|-------------|
|n|integer|
|limit|integer|


### Example
```
> (prime-above 125)
127
> (prime-above 125 126)
#f
```

