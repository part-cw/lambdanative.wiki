# [(timestamp-tsq-load filename)](../blob/master/modules/timestamp/query.scm)
timestamp-tsq-load loads a timestamp request (as u8vector) from file

|Parameter | Description |
|:--------:|-------------|
| filename | Filename to load TSQ from |

### Example
Example 1: Load TSQ from file and display its version and policy.

    > (define tsq (timestamp-tsq-load "DemoConsole.tsq"))
    > (timestamp-tsq-getversion tsq)
    1
    > (timestamp-tsq-getpolicy tsq) 
    ""
    