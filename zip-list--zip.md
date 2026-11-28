# (zip-list->zip zipfile filelist)

`zip-list->zip` archives all files listed in `filelist` into `zipfile` in a single operation (creating the archive if it does not exist, or overwriting existing entries). Each item in `filelist` may be either a file path string (stored using its basename) or a `(srcfile . arcname)` pair specifying a custom internal archive path. Returns `#t` on success or `#f` on failure.

| Parameter | Description |
| :--- | :--- |
| `zipfile` | Path to the target zip archive |
| `filelist` | List of source file path strings and/or `(srcfile . arcname)` pairs |

### Example

Example 1: Archive multiple files with both default and custom internal paths

```scheme
> (zip-list->zip "export.zip" '("/tmp/summary.csv" ("/tmp/raw.dat" . "data/session1.dat")))
#t