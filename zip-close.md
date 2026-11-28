# (zip-close fptr)

`zip-close` writes any pending modifications to disk and closes the open zip archive `fptr`. Returns `0` on success or `-1` on failure. *(Note: `zip-close` takes one argument `fptr`; `zip-discard` can be used instead to close without saving changes.)*

| Parameter | Description |
| :--- | :--- |
| `fptr` | Open zip archive pointer returned by `zip-open` |

### Example

Example 1: Commit changes and close an open zip archive

```scheme
> (define zh (zip-open "archive.zip" ZIP_CREATE))
> (zip-close zh)
0