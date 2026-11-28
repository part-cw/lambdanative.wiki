# (dir->zip zipfile srcdir . prefix)

`dir->zip` recursively archives all files and subdirectories inside `srcdir` into `zipfile` (creating the archive if it does not exist, or overwriting existing entries). Returns `#t` on success or `#f` on failure.

| Parameter | Description |
| :--- | :--- |
| `zipfile` | Path to the target zip archive |
| `srcdir` | Path to the source directory on disk |
| `prefix` | Optional top-level folder prefix inside the archive |

### Example

Example 1: Archive a directory tree at the root of the archive, or under a top-level folder

```scheme
> (dir->zip "backup.zip" "/tmp/session_data")
#t
> (dir->zip "backup.zip" "/tmp/session_data" "2026-11-28")
#t