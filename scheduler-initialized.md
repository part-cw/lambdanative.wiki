# [(scheduler-initialized?)](../blob/master/modules/scheduler/scheduler.scm)
scheduler-initialized? checks if scheduler is already initialized.

### Example
Example 1: Check if the scheduler was already initialized?

    > (scheduler-initialized?)
    #f
    > (scheduler-init)
    > (scheduler-initialized?)
    #t