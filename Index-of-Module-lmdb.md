# Module: [lmdb](../blob/master/modules/lmdb)

Interface to the LMDB key-value database

### Functions in this module:

| Function | Short Description |
|----------|-------------------|
| [(make-lmdb dbname)](make-lmdb) | Creates an LMDB database |
| [(lmdb-open dbname)](lmdb-open) | Opens or creates LMDB database |
| [(lmdb-delete dbname)](lmdb-delete) | Delete LMDB database |
| [(lmdb-ref db key)](lmdb-ref) | Lookup key in database |
| [(lmdb-set! db key value)](lmdb-set-) | Set a database key value pair |
| [(lmdb-close db)](lmdb-close) | Close database handle |
| [(lmdb-count db)](lmdb-count) | Return number of key-value pairs |
| [(lmdb-index db)](lmdb-index) | Return a list of database keys |
| [(table->lmdb t dbfile . key)](table--lmdb) | Save table to database |
| [(lmdb->table dbfile . key)](lmdb--table) | Load database into table |

