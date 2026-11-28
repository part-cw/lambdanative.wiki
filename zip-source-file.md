# (zip-source-file fptr fname start len)

`zip-source-file` creates a `libzip` data source from the file `fname` on disk, reading `len` bytes starting at byte offset `start` (`-1` reads to the end of the file). Returns a `zip_source_t` pointer on success or `#f` on failure.

| Parameter | Description |
| :--- | :--- |
| `fptr` | Open zip archive pointer returned by `zip-open` |
| `fname` | Path to the source file on disk |
| `start` | Starting byte offset in `fname` |
| `len` | Number of bytes to read (`-1` for entire file) |

### Example

Example 1: Create a data source from an entire file on disk

```scheme
> (define zh (zip-open "archive.zip" ZIP_CREATE))
> (define zs (zip-source-file zh "/tmp/data.csv" 0 -1))