# [(rsa-sign priv-key msg)](../blob/master/modules/rsa/rsa.scm)

Returns an RSA signature.

| Parameter |  Description |
|:--------:|-------------|
|priv-key|private key|
|msg|message to sign|


### Example
```
> (define priv (rsa-key-gen 32))
> (define pub  (rsa-pub-key priv))
> (rsa-sign priv "test123")
#u8(32 154 207 32 118 129 132 185)
> (rsa-verify? pub "test123" '#u8(32 154 207 32 118 129 132 185))
#t
> (u8vector->string (rsa-verify pub '#u8(32 154 207 32 118 129 132 185)))
"test123"
```

