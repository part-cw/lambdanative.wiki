# [(time->timestamp arg1)](../blob/master/modules/ln_core/time.scm)
time->timestamp convert time object to string timestamp of format `YYMMDD-hhmmss`.

|Parameter | Description |
|:--------:|-------------|
| arg1 | Time object to be converted |

### Example
Example 1: Timestamp of current time.

     > (time->timestamp (current-time))
     "130808-233853"
