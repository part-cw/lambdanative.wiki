# (zipentry->u8vector zipfile filename)

`zipentry->u8vector` reads the uncompressed contents of `filename` from `zipfile` and returns them as a `u8vector` (or `#f` if the entry is not found).

| Parameter | Description |
| :--- | :--- |
| `zipfile` | Path to the zip archive on disk |
| `filename` | Entry path/filename inside the archive |

### Example

Example 1: Read a text entry from a zip archive into a string

```scheme
> (u8vector->string (zipentry->u8vector "archive.zip" "README.txt"))
"Hello from LambdaNative\n"