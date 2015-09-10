# [(lmdb-index db)](../blob/master/modules/lmdb/lmdb.scm)

Return a list of keys in an LMDB database

| Parameter |  Description |
|:--------:|-------------|
|db|database handle|


### Example
```
> (define db (lmdb-open "test.db"))
> (lmdb-set! db 'test 123)
#t
> (lmdb-set! db 'test2 456)
#t
> (lmdb-count db)
2
> (lmdb-index db)
(test test2)
> (lmdb-close db)
```

