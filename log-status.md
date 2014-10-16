# [(log-status s . x)](../blob/master/modules/ln_core/log.scm)
log-status logs message with STATUS prefix. 

**Note**: The logger only writes logfiles if the folder `log` exists.
It may need to be created using `(if (not (file-exists? log:path)) (create-directory log:path))`

|Parameter | Description |
|:--------:|-------------|
| s | String to log |
| _x_ | Optional: Additional information to be logged (e.g. values needed for debugging) |

### Example
Example 1: Log status message, as used in [serial](../blob/master/modules/serial/serial.scm) module.

    (log-status "rs232: starting device detection..")
