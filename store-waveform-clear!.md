# [(store-waveform-clear! store ids)](../blob/master/modules/ln_store/waveform.scm)
store-waveform-clear! clear waveform data from the data store buffer

|Parameter | Description |
|:--------:|-------------|
| store | Store name |
| ids | Id or list of ids to be cleared |

### Example
Example 1: Clear data from "WAV1" waveform buffer before it is dispatched by the scheduler

    (store-waveform-clear! "mystore" "WAV1")
