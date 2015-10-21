# [(rsa-key-n key)](../blob/master/modules/rsa/rsa.scm)

Returns the public modulus of the key.

| Parameter |  Description |
|:--------:|-------------|
|key|RSA key|


### Example
```
> (define key (make-rsa-key 32 10469049371575957133 65537 10095091988802462353))
> (rsa-key-n key)
10469049371575957133
```

