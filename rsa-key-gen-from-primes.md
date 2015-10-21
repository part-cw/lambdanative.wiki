# [(rsa-key-gen-from-primes size p q . o)](../blob/master/modules/rsa/rsa.scm)

Generates an RSA key from the prime arguments.

| Parameter |  Description |
|:--------:|-------------|
|size|optional bit length|
|p|prime number|
|q|prime number|
|o|optional argument|


### Example
```
> (rsa-key-gen-from-primes 32 2936546443 3213384203)
#<Rsa-Key #6 bits: 32 n: 9436251951312039929 e: 65537 d: 5772301760555853353>
```

