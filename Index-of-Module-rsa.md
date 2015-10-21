# Module: [rsa](../blob/master/modules/rsa)

This module provides RSA public key cryptography.

### Functions in this module:

| Function | Short Description |
|----------|-------------------|
| [(make-rsa-key bits n e d)](make-rsa-key) | Make an RSA key |
| [(rsa-key-gen . size)](rsa-key-gen) | Generate RSA key |
| [(rsa-key-gen-from-primes size p q . o)](rsa-key-gen-from-primes) | Generate RSA key |
| [(rsa-pub-key key)](rsa-pub-key) | Generate public key |
| [(rsa-encrypt key msg)](rsa-encrypt) | Returns encrypted message |
| [(rsa-decrypt key msg)](rsa-decrypt) | Decrypts a message |
| [(rsa-sign priv-key msg)](rsa-sign) | Signs a message |
| [(rsa-verify pub-key sig)](rsa-verify) | Returns the verified signature message |
| [(rsa-verify? pub-key msg sig)](rsa-verify-) | Check valid signature |
| [(rsa-key? key)](rsa-key-) | Returns true if RSA key |
| [(rsa-key-bits key)](rsa-key-bits) | Returns key bit length |
| [(rsa-key-n key)](rsa-key-n) | Key public modulus |
| [(rsa-key-e key)](rsa-key-e) | Key public exponent |
| [(rsa-key-d key)](rsa-key-d) | Key private exponent |
| [(pkcs1-pad v)](pkcs1-pad) | Apply PKCS padding |
| [(pkcs1-unpad v)](pkcs1-unpad) | Remove PKCS padding |

