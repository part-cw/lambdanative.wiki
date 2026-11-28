# (zip-open fname flags)

`zip-open` opens the zip archive at `fname` using `flags` (`0` for reading an existing archive, or `ZIP_CREATE` to create the archive if it does not exist). Returns an archive pointer on success or `#f` on failure.

| Parameter | Description |
| :--- | :--- |
| `fname` | Path to the zip archive on disk |
| `flags` | Bitwise flags (`0`, `ZIP_CREATE`, `ZIP_EXCL`, `ZIP_CHECKCONS`, or `ZIP_TRUNCATE`) |

### Example

Example 1: Open an existing zip archive for reading, or create a new one for writing

```scheme
> (define zh-read (zip-open "archive.zip" 0))
> (define zh-write (zip-open "new.zip" ZIP_CREATE))