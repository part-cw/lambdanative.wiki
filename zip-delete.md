# (zip-delete fptr idx)

`zip-delete` marks the entry at index `idx` in the open zip archive `fptr` for deletion when `zip-close` is called. Returns `0` on success or `-1` on failure.

| Parameter | Description |
| :--- | :--- |
| `fptr` | Open zip archive pointer returned by `zip-open` |
| `idx` | Zero-based entry index (e.g. returned by `zip-name-locate`) |

### Example

Example 1: Locate and remove an entry from an existing zip archive

```scheme
> (define zh (zip-open "archive.zip" 0))
> (define idx (zip-name-locate zh "old.txt" 0))
> (if (>= idx 0) (zip-delete zh idx))
0
> (zip-close zh)
0