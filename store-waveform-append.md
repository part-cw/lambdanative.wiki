# [(store-waveform-append store id data)](../blob/master/modules/ln_store/waveform.scm)
store-waveform-append appends waveform data to the waveform data store buffer.

|Parameter | Description |
|:--------:|-------------|
| store | Store name |
| id | Id under which waveform is to be stored |
| data | f32vectors _(preferred)_ or list of values |

### Example
Example 1: In a monitor loopback driver the following simulated PLETH waveform data is stored and waveform scaling is disabled.

    (store-waveform-append store "PLETH" 
      '(3.1 3.0 2.9 2.8 2.8 2.7 2.6 2.6 2.5 2.5 
        2.5 2.4 2.4 2.3 2.3 2.3 2.3 2.2 2.2 2.2
        2.2 2.2 2.2 2.2 2.2 2.2 2.2 2.2 2.2 2.2 
        2.3 2.4 2.5 2.7 2.9 3.3 3.6 3.9 4.4 4.7 
        4.9 5.2 5.4 5.7 5.8 5.8 5.9 6.0 6.0 6.0 
        5.9 5.9 5.8 5.7 5.5 5.4 5.2 5.1 4.8 4.6
        4.4 4.2 3.9 3.8 3.7 3.6 3.5 3.4 3.3 3.2 
        3.2 3.1 3.1 3.0 3.0 2.9 2.9 2.9 2.8 2.7
        2.7 2.7 2.6 2.6 2.5 2.5 2.5 2.4 2.4 2.3 
        2.3 2.2)
    )
    (store-waveform-scale store "PLETH" '(0 0 0 0))
