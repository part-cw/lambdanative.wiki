# (zip-dir-add fptr dirname flags)

`zip-dir-add` adds an explicit directory entry named `dirname` to the open zip archive `fptr`. Returns the new entry index (`>= 0`) on success or `-1` on failure.

| Parameter | Description |
| :--- | :--- |
| `fptr` | Open zip archive pointer returned by `zip-open` |
| `dirname` | Directory name inside the archive |
| `flags` | Bitwise encoding flags such as `ZIP_FL_ENC_UTF_8` |

### Example

Example 1: Add an empty directory entry to an archive

```scheme
> (define zh (zip-open "archive.zip" ZIP_CREATE))
> (zip-dir-add zh "logs" ZIP_FL_ENC_UTF_8)
0
> (zip-close zh)
0