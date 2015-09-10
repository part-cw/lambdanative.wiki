# [(lmdb-open dbname)](../blob/master/modules/lmdb/lmdb.scm)

Open an LMDB database, or create a new database. Returns the database handle.

| Parameter |  Description |
|:--------:|-------------|
|dbname|name of database|


### Example
```
> (define db (lmdb-open "test.db"))
> (lmdb-ref db 'test)
#f
> (lmdb-set! db 'test 123)
#t
> (lmdb-ref db 'test)     
123
```

