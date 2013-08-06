# Module: [ln_store](../blob/master/modules/ln_store)
The ln_store module provides logical storing of data and instances. It provides thread-safe access to numeric data, waveform data, raw data, and messages/events. Finally it supports save and reliable data exchange between applications using fifos. 

**Note**: Both raw and waveform stores buffer internally and are placed into the main data store every second using the [scheduler](Index-of-Module-scheduler). Hence if you are using these two store types **scheduler** needs to be listed in the application's MODULES file.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(store-clear! store ids0)](Function-348) | Append a waveform data to the data store |
| [(store-clearexpired! store timeout ids . thunk)](Function-349) | Clear entries older than timeout from the datastore |
| [(store-set! store id val . category)](Function-350) | Sets a value in the data store |
| [(store-setnew! store id val . c)](Function-351) | Set a parameter in the store only if the value differs from any previous value. Used if one wants to timeout on stagnant values |
| [(store-clearcat store category)](Function-352) | Clear a category field in a data store. **NOT** all the elements from that category |
| [(store-listcat store category)](Function-353) | Return a list of all elements in a category |
| [(store-ref store id . fback)](Function-354) | Returns a value from the data store |
| [(store-timedref store id . fback)](Function-355) | Returns a value from the data store if it is newer than the default timeout |
| [(store-timedrefsec store id tout . fback)](Function-356) | Returns a value from the data store if it is newer than the specified timeout in seconds |
| [(store-timestamp store id)](Function-357) | Returns the timestamp when an item was last set |
| [(store-event-add store priority id . payload)](Function-358) | Register a new message/event |
| [(store-event-clear store)](Function-359) | Clear the events for a store |
| [(store-event-listnew store . tstamp)](Function-360) | Lists the message(s)/event(s) that are newer than the timestamp |
| [(store-fifo-import! store name)](Function-364) | Specified which variables are to be imported continuously from a fifo |
| [(store-fifo-export store name parameters)](Function-365) | Marks variables for export through a fifo whenever they are assigned a new value |
| [(store->file store fname . params)](Function-366) | Save store values to a file |
| [(file->store store fname)](Function-367) | Loads store values from a file |
| [(store? name)](Function-368) | Tests if a store exists |
| [(make-store name)](Function-369) | Creates a store |
| [(store-raw-append store id data)](Function-376) | Appends raw binary data to the data store buffer |
| [(store-raw-clear store . auxid)](Function-377) | Clear raw data from store buffer |
| [(store-raw-length store id)](Function-379) | Get the length of the current raw binary data in a given store |
| [(store-waveform-append store id data)](Function-380) | Append waveform data to the data store buffer |
| [(store-waveform-scale store id lst)](Function-381) | Set waveform scaling information |
| [(store-waveform-clear store . auxid)](Function-382) | Clear waveform data from the data store buffer  |