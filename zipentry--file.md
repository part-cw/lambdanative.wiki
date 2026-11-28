# (zipentry->file zipfile zipfilename . dstfile)

`zipentry->file` extracts `zipfilename` from `zipfile` and writes it to `dstfile` on disk (defaulting to `(string-append (system-directory) (system-pathseparator) zipfilename)` if `dstfile` is omitted). Returns `#t` on success or `#f` on failure.

| Parameter | Description |
| :--- | :--- |
| `zipfile` | Path to the zip archive on disk |
| `zipfilename` | Entry path/filename inside the archive |
| `dstfile` | Optional destination file path on disk |

### Example

Example 1: Extract an entry to the application directory or to an explicit path

```scheme
> (zipentry->file "archive.zip" "README.txt")
#t
> (zipentry->file "archive.zip" "data/session1.csv" "/tmp/session1.csv")
#t