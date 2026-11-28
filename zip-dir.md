# (zip-dir zipfile)

`zip-dir` opens `zipfile` and returns a list of strings containing the names of all entries inside the archive.

| Parameter | Description |
| :--- | :--- |
| `zipfile` | Path to the zip archive on disk |

### Example

Example 1: List all entries inside a zip archive

```scheme
> (zip-dir "archive.zip")
("README.txt" "data/session1.csv")