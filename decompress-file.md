# [(decompress-file src dst)](../blob/master/modules/ln_core/file-compress.scm)
decompress-file decompresses a file using the FastLZ algorithm. It allows for very fast compression and decompression but files are about 33% larger than zip.

|Parameter | Description |
|:--------:|-------------|
| src | Source file name |
| dst | Destination file name |

### Example
Example 1: Decompress an existing file example.scm.flz to example.scm

    (compress-file "./example.scm.flz" "./example.scm")



