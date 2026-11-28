# (zip-file-add fptr fname sptr flags)

`zip-file-add` adds or replaces an entry named `fname` in the open zip archive `fptr` using the data source `sptr`. On success (`>= 0`), returns the new entry index and transfers ownership of `sptr` to `fptr`; returns `-1` on failure.

| Parameter | Description |
| :--- | :--- |
| `fptr` | Open zip archive pointer returned by `zip-open` |
| `fname` | Entry path/filename inside the archive |
| `sptr` | `zip_source_t` pointer returned by `zip-source-file` or `zip-source-buffer` |
| `flags` | Bitwise flags such as `ZIP_FL_OVERWRITE` and `ZIP_FL_ENC_UTF_8` |

### Example

Example 1: Add a file source to an archive and commit with `zip-close`

```scheme
> (define zh (zip-open "archive.zip" ZIP_CREATE))
> (define zs (zip-source-file zh "/tmp/data.csv" 0 -1))
> (zip-file-add zh "data.csv" zs (bitwise-ior ZIP_FL_OVERWRITE ZIP_FL_ENC_UTF_8))
0
> (zip-close zh)
0