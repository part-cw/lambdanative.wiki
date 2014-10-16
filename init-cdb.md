# [(init-cdb filename)](../blob/master/modules/cdb/cdb.scm)

Initialize the query of a constant database.

|Parameter | Description |
|:--------:|-------------|
| filename | Name of cdb database file to query |

### Example:

```
> (define cdbm (make-cdb "test.cdb"))
> (cdb-make-add cdbm "A" 1)
> (cdb-make-exists cdbm "A")
#t
> (cdb-make-exists cdbm "B")
#f
> (cdb-make-finish cdbm)
> (define cdb (init-cdb "test.cdb"))
> (cdb-find cdb "A")
1
> (cdb-find cdb "B")
#f
> (cdb-finish cdb)
```