# [(rsa-key-gen . size)](../blob/master/modules/rsa/rsa.scm)

Generates an RSA of the desired size (default 128 bits).

| Parameter |  Description |
|:--------:|-------------|
|size|optional bit length|


### Example
```
> (rsa-key-gen 32)
#<Rsa-Key #5 bits: 32 n: 10469049371575957133 e: 65537 d: 10095091988802462353>
```

