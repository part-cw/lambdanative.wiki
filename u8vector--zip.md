# (u8vector->zip zipfile u8vec arcname)

`u8vector->zip` writes the contents of `u8vec` directly into `zipfile` under the entry name `arcname` (creating the archive if it does not exist, or overwriting an existing entry with the same name). Returns `#t` on success or `#f` on failure.

| Parameter | Description |
| :--- | :--- |
| `zipfile` | Path to the target zip archive |
| `u8vec` | `u8vector` containing the binary data to store |
| `arcname` | Path/filename inside the archive |

### Example

Example 1: Store an in-memory `u8vector` inside a zip archive

```scheme
> (u8vector->zip "backup.zip" (string->u8vector "hello world\n") "notes/readme.txt")
#t