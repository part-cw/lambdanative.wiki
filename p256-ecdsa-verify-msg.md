# [(p256-ecdsa-verify-msg key-x key-y msg sgn)](../blob/master/modules/p256ecdsa/p256ecdsa.scm)

Validates a message signed with the P256 Elliptic Curve Digital Signature Algorithm (ECDSA). The signature is a DER encoded X,Y key pair.

| Parameter |  Description |
|:--------:|-------------|
|key-x|private key X|
|key-y|private key Y|
|msg|original message|
|sgn|signature to validate|


### Example
```
> (p256-ecdsa-verify-msg key-x key-y msg sgn)
#t
```

