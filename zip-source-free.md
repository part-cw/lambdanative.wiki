# (zip-source-free sptr)

`zip-source-free` frees an unused `libzip` data source pointer. Only call this if `zip-file-add` fails (`< 0`); once `zip-file-add` succeeds, the archive takes ownership of `sptr` and frees it during `zip-close`.

| Parameter | Description |
| :--- | :--- |
| `sptr` | `zip_source_t` pointer returned by `zip-source-file` or `zip-source-buffer` |

### Example

Example 1: Free a data source when `zip-file-add` fails

```scheme
> (if (< (zip-file-add zh "data.csv" zs ZIP_FL_OVERWRITE) 0)
    (zip-source-free zs))