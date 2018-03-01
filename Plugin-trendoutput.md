# Plugin: [trendoutput](../blob/master/plugins/trendoutput)
The trend output plug-in saves the trend data in CSV format to a disk. After an initial header with timestamps and software version information all data columns are stored automatically every second. Events, which occurred in the past second are added to the end of the row.  All functions in this file are private and should not be called by an end-user. 

_Note:_ This plugin, like all other plugins, will not run if (scheduler-init) and (scheduler-startcase) have not been called.

**Requires trendoutput** to be listed in the application's **PLUGINS** file, and **scheduler ln_store csv** to be listed in the application's **MODULES** file.

### Examples 
Example 1: Initialize a trendoutput plugin to save the store values of variables "HR" "SP" and "SQI" into the Trends file.

    (set! store (make-store "store"))
    (scheduler-startcase store (time->timestamp (current-time)))
    (make-instance store "TRENDOUT" "trendoutput" '("Trends" ("HR" "SP" "SQI")))
    (scheduler-init)
