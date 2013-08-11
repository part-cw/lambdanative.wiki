# [(log-verbose n)](../blob/master/modules/ln_core/log.scm)
log-verbose sets the minimum verbosity for (log-debug  s v . x)](Function-90) messages to be written to the logfile. By default this is zero and this can be used to raise the threshold.

|Parameter | Description |
|:--------:|-------------|
| n | Minimum verbosity of `log-debug` messages to be logged |

### Example
Example 1: Set minimum level for `log-debug` message keeping to 3

    (log-verbose 3)
