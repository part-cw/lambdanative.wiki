# [(timestamp-tsq-getpolicy tsq)](../blob/master/modules/timestamp/query.scm)
timestamp-tsq-getpolicy returns policy of timestamp request.

|Parameter | Description |
|:--------:|-------------|
| tsq | Timestamp query |

### Example
Example 1: Load TSQ from file and display its version and policy.

    > (define tsq (timestamp-tsq-load "DemoConsole.tsq"))
    > (timestamp-tsq-getversion tsq)
    1
    > (timestamp-tsq-getpolicy tsq) 
    ""