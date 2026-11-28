# (zip-source-buffer fptr u8vec)

`zip-source-buffer` creates a `libzip` data source by copying the contents of `u8vec` into an internal buffer owned by `libzip`. Returns a `zip_source_t` pointer on success or `#f` on failure.

| Parameter | Description |
| :--- | :--- |
| `fptr` | Open zip archive pointer returned by `zip-open` |
| `u8vec` | `u8vector` containing the binary data |

### Example

Example 1: Create a data source from an in-memory `u8vector`

```scheme
> (define zh (zip-open "archive.zip" ZIP_CREATE))
> (define zs (zip-source-buffer zh (string->u8vector "hello\n")))