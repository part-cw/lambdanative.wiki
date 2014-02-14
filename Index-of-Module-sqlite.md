# Module: [sqlite](../blob/master/modules/sqlite)
Module sqlite provides functions for the interact with a [SQlite](http://www.sqlite.org/) self-contained, serverless, zero-configuration, transactional SQL database. 

**Note**: This requires [libsqlite](http://www.sqlite.org/amalgamation.html) to be included in the applications `LIBRARIES` file.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(sqlite-open dbname)](Function-537) | Make a connection to an SQlite database file |
| [(sqlite-close db)](Function-538) | Close the connection to an SQlite database |
| [(sqlite-query db q)](Function-539) | Query an SQlite database |