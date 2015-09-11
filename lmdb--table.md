# [(lmdb->table dbfile . key)](../blob/master/modules/lmdb/lmdb.scm)

Loads the specified database into a table.

| Parameter |  Description |
|:--------:|-------------|
|dbfile|Name of database|
|key|Optional encryption key|


### Example
```
> (lmdb->table "test.db")
#<table #2>
```

