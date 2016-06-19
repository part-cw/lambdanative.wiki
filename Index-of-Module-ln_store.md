# Module: [ln_store](../blob/master/modules/ln_store)
The ln_store module provides logical storing of data and instances. It provides thread-safe access to numeric data, waveform data, raw data, and messages/events. Finally it supports save and reliable data exchange between applications using fifos. 

**Note**: Both raw and waveform stores buffer internally and are placed into the main data store every second using the [scheduler](Index-of-Module-scheduler). Hence if you are using these two store types **scheduler** needs to be listed in the application's MODULES file.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(store-clear! store ids0)](store-clear!) | Clear entries from the data store |
| [(store-clearexpired! store timeout ids . thunk)](store-clearexpired!) | Clear entries older than timeout from the data store |
| [(store-set! store id val . category)](store-set!) | Sets a value in the data store |
| [(store-setnew! store id val . c)](store-setnew!) | Set a parameter in the store only if the value differs from any previous value. Used if one wants to timeout on stagnant values |
| [(store-clearcat! store category)](store-clearcat!) | Clear a category field in a data store. **NOT** all the elements from that category |
| [(store-listcat store category)](store-listcat) | Return a list of all elements in a category |
| [(store-getcat store)](store-getcat) | Return a list of all category names |
| [(store-ref store id . fback)](store-ref) | Returns a value from the data store |
| [(store-timedref store id . fback)](store-timedref) | Returns a value from the data store if it is newer than the default timeout |
| [(store-timedrefsec store id tout . fback)](store-timedrefsec) | Returns a value from the data store if it is newer than the specified timeout in seconds |
| [(store-timestamp store id)](store-timestamp) | Returns the timestamp when an item was last set |
| [(store-event-add store priority id . payload)](store-event-add) | Register a new message/event |
| [(store-event-clear! store)](store-event-clear!) | Clear the events for a store |
| [(store-event-listnew store . tstamp)](store-event-listnew) | Lists the message(s)/event(s) that are newer than the timestamp |
| [(store-fifo-import! store name)](store-fifo-import!) | Specified which variables are to be imported continuously from a fifo |
| [(store-fifo-export store name parameters)](store-fifo-export) | Marks variables for export through a fifo whenever they are assigned a new value |
| [(store->file store fname params)](store--file) | Save store values to a file |
| [(file->store store fname)](file--store) | Loads store values from a file |
| [(store? name)](store?) | Tests if a store exists |
| [(destroy-store! name)](destroy-store!) | Destroys a data store |
| [(make-store name)](make-store) | Creates a store |
| [(store-raw-append store id data)](store-raw-append) | Appends raw binary data to the data store buffer |
| [(store-raw-clear! store . auxid)](store-raw-clear!) | Clear raw data from store buffer |
| [(store-raw-length store id)](store-raw-length) | Get the length of the current raw binary data in a given store |
| [(store-waveform-append store id data)](store-waveform-append) | Append waveform data to the data store buffer |
| [(store-waveform-scale store id lst)](store-waveform-scale) | Set waveform scaling information |
| [(store-waveform-clear! store . auxid)](store-waveform-clear!) | Clear waveform data from the data store buffer  |
