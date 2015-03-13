# [(cdb->table cdbfile . key)](../blob/master/modules/cdb/cdb.scm)
cdb->table loads a data table from a (optionally encrypted) cdb file.

|Parameter | Description |
|:--------:|-------------|
| cdbfile | Filename (and path) to cdb database file |
| _key_ | Optional: u8vector encryption key (minimum length 24) |

### Example
Example 1: Save a database table to an encrypted cdb file.

    (define (dbsave file key db)
      (let ((filepath (string-append (system-directory) (system-pathseparator) file)))
        (table->cdb db filepath key)
      ))