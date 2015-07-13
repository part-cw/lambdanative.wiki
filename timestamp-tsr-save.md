# [(timestamp-tsr-save filename tsr)](../blob/master/modules/timestamp/reply.scm)
timestamp-tsr-save save timestamp response (TSR) to file.

|Parameter | Description |
|:--------:|-------------|
| filename | Filename for which TSR is written _(.tsr is appended)_ |
| tsr | Timestamp response |

### Example
Example 1, as used in the Timestamp response verification piece of [modules/timestamp/timestamp.scm](../blob/master/modules/timestamp/timestamp.scm)

    (let* ((tsq (timestamp-tsq-generate filename))
           (tsr (timestamp-tsr-request tsq)))
      (if (and tsq tsr (timestamp-tsr-granted? tsr)
               (fx= (timestamp-tsq-getnonce tsq) (timestamp-tsr-getnonce tsr))
               (equal? (timestamp-tsq-getmessage tsq) (timestamp-tsr-getmessage tsr)))
        (if (timestamp-tsr-save filename tsr)
          tsr
          #f
        )
        #f
      )
    )