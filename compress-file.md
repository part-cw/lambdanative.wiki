# [(compress-file src dst)](../blob/master/modules/ln_core/file-compress.scm)
compress-file compresses a file using the FastLZ algorithm. It allows for very fast compression and decompression but files are about 33% larger than zip.

|Parameter | Description |
|:--------:|-------------|
| src | Source file name |
| dst | Destination file name |

### Example
Example 1: Compress an existing file example.scm to example.scm.flz

    (compress-file "./example.scm" "./example.scm.flz")
