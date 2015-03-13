# Module: [cdb](../blob/master/modules/cdb)

The cdb module provides an interface to constant database library [libtinycdb](http://www.corpit.ru/mjt/tinycdb.html). 

Note that constant databases cannot be updated once created.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(make-cdb filename)](make-cdb) | Initialize the creation of a constant database |
| [(cdb-make-add handle key value)](cdb-make-add) | Add a key value pair to the database |
| [(cdb-make-put handle key value flag)](cdb-make-put) | Add or replace a key value pair in the database |
| [(cdb-make-exists handle key)](cdb-make-exists) | Query the existence of a key in the database |
| [(cdb-make-finish handle)](cdb-make-finish) | Finalize the creation of the database |
| [(init-cdb filename)](init-cdb) | Initialize query of a constant database |
| [(cdb-find handle key)](cdb-find) | Return the value associated with a key |
| [(cdb-finish handle)](cdb-finish) | Cleanup the query interface |
| [(cdb->table cdbfile . key)](cdb->table) | Load table from (optionally encrypted) cdb file |
| [(table->cdb t cdbfile . key)](table->cdb) | Store table as (optionally encrypted) cdb file |
