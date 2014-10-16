# Module: [cdb](../blob/master/modules/cdb)

The cdb module provides an interface to constant database library [libtinycdb](http://www.corpit.ru/mjt/tinycdb.html). 

Note that constant databases cannot be updated once created.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [make-cdb](make-cdb) | Initialize the creation of a constant database |
| [cdb-make-add](cdb-make-add) | Add a key value pair to the database |
| [cdb-make-put](cdb-make-put) | Add or replace a key value pair in the database |
| [cdb-make-exists](cdb-make-exists) | Query the existence of a key in the database |
| [cdb-make-finish](cdb-make-finish) | Finalize the creation of the database |
| [init-cdb](init-cdb) | Initialize query of a constant database |
| [cdb-find](cdb-find) | Return the value associated with a key |
| [cdb-finish](cdb-finish) | Cleanup the query interface |

