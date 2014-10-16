# [(log-warning s . x)](../blob/master/modules/ln_core/log.scm)
log-warning logs message with WARNING prefix. 

**Note**: The logger only writes logfiles if the folder `log` exists.
It may need to be created using `(if (not (file-exists? log:path)) (create-directory log:path))`

|Parameter | Description |
|:--------:|-------------|
| s | String to log |
| _x_ | Optional: Additional information to be logged (e.g. values needed for debugging) |

### Example
Example 1: As used in the [redcap](../blob/master/modules/redcap/redcap.scm) module:

    (log-warning "Cannot import to REDCap, no valid connection")
