# [(dbclear id)](../blob/master/modules/uiform/uiform.scm)
dbclear clears a database table variable.

|Parameter | Description |
|:--------:|-------------|
| id | Parameter name to be cleared |

Example 1: Clear all medication fields in the database.

    (for-each dbclear (uiget 'clear_med_fields '()))