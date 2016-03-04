# [(hid-device-info->vendor_id ptr)](../blob/master/modules/hidapi/hidapi.scm)

Returns the vendor id from the specified HID device enumeration.

| Parameter |  Description |
|:--------:|-------------|
|ptr|Enumeration pointer|


### Example
```
> (define e (hid-enumerate 0 0))
> (hid-device-info->vendor_id e) 
0
```

