#[(localnotification-schedule-batch nfs0)](../blob/master/modules/localnotification/localnotification.scm)
localnotification-schedule-batch schedules a list of multiple new local notifications at once.

|Parameter | Description |
|:--------:|-------------|
| nfs0 | List of notifications to schedule |
This is a list of `(string time . repeatmin)` lists. The function returns a list of ids, which can be used for cancellations.

### Example
Example 1: Schedule three notifications, 5 min apart

    (localnotification-schedule-batch (list (list "one" (fl+ ##now 300.))
      (list "two" (fl+ ##now 600.)) (list "three" (fl+ ##now 900.))))