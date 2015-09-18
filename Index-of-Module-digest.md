# Module: [digest](../blob/master/modules/digest)

This module contains procedures to compute message digests. Supports `crc32`, `md5`, `sha-1`, `sha-224` and `sha-256`.

### Functions in this module:

| Function | Short Description |
|----------|-------------------|
| [(digest-string str algorithm #!optional result-type)](digest-string) | Compute digest of a string |
| [(digest-substring str start end algorithm #!optional result-type)](digest-substring) | Compute digest of a substring |
| [(digest-u8vector u8vect start end algorithm #!optional result-type)](digest-u8vector) | Compute digest of a u8vector |
| [(digest-subu8vector u8vect start end algorithm #!optional result-type)](digest-subu8vector) | Compute digest of a u8vector section |
| [(digest-file filename algorithm #!optional result-type)](digest-file) | Compute digest of a file |

