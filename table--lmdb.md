# [(table->lmdb t dbfile . key)](../blob/master/modules/lmdb/lmdb.scm)

Saves table key-values to the specified database

| Parameter |  Description |
|:--------:|-------------|
|t|Table to save to database|
|dbfile|Name of LMDB database|
|key|Optional encryption key|


### Example
```
> (table t "test.db")
#t
```

