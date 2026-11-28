# (file->zip zipfile srcfile . arcname)

`file->zip` adds `srcfile` to `zipfile` (creating the archive if it does not exist, or overwriting an existing entry with the same name). Returns `#t` on success or `#f` on failure.

| Parameter | Description |
| :--- | :--- |
| `zipfile` | Path to the target zip archive |
| `srcfile` | Path to the source file on disk |
| `arcname` | Optional path/filename inside the archive (defaults to the basename of `srcfile`) |

### Example

Example 1: Add a file using its original filename, or under a custom subfolder path

```scheme
> (file->zip "backup.zip" "/tmp/data.csv")
#t
> (file->zip "backup.zip" "/tmp/data.csv" "exports/2026/data.csv")
#t
