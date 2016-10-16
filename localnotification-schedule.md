#[(localnotification-schedule str time . repeataftermin)](../blob/master/modules/localnotification/localnotification.scm)
localnotification-schedule schedule one new local notification, which optionally is repeating.

|Parameter | Description |
|:--------:|-------------|
| str | Notification text |
| time | Time (Unix epoch) value of scheduled notification |
| _repeataftermin_ | Optional: Repetition interval in minutes |

### Example
Example 1: Schedule a Tea timer to alert in 5min

    (set! teanotification-id (localnotification-schedule "Your tea is ready."
      (fl+ ##now 300.)))