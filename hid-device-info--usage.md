# [(hid-device-info->usage ptr)](../blob/master/modules/hidapi/hidapi.scm)

Returns the usage from the specified HID device enumeration.

| Parameter |  Description |
|:--------:|-------------|
|ptr|Enumeration pointer|


### Example
```
> (define e (hid-enumerate 0 0))
> (hid-device-info->usage e)
1
```

