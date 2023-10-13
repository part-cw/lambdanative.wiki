# [(btle-get-scanresults)](../blob/master/modules/bluetooth/bluetooth.scm)

Gets the results of the current BTLE scan and returns them as a vector of JSON dictionaries.

### Example
```
> (btle-startscan)
> (btle-get-scanresults)
#(((macAddress . 15:09:A2:B8:9C:AD) (rssi . -68)) ((macAddress . 74:B8:73:31:53:E2) (rssi . -58)) ((macAddress . 44:73:D3:F6:C8:A9) (rssi . -60)) ((macAddress . 7F:1A:F9:A5:48:DA) (rssi . -56)) ((macAddress . 37:C0:2F:05:15:1A) (rssi . -62)))
> (btle-stopscan)
```