# [(timestamp-tsq-save filename tsq)](../blob/master/modules/timestamp/query.scm)
timestamp-tsq-save saves a timestamp request to file.

|Parameter | Description |
|:--------:|-------------|
| filename | Filename for which TSQ is written _(.tsq is appended)_ |
| tsq | Timestamp query |

### Example
Example 1: 

    > (define tsq (timestamp-tsq-generate "DemoConsole"))
    > (timestamp-tsq-save "DemoConsole" tsq)
    #t