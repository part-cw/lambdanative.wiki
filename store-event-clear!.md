# [(store-event-clear! store)](../blob/master/modules/ln_store/event.scm)
store-event-clear! clears the events for a store

|Parameter | Description |
|:--------:|-------------|
| store | Store name |

### Example
Example 1: From the startcase procedure of [(scheduler-startcase store name)](scheduler-startcase), which clears the events at the beginning of a new case.

    (define (scheduler-startcase store name)
      (store-event-clear! store)
      ;; some more stuff here
    )
