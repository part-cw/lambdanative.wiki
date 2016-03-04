# [(hid-device-info->manufacturer_string ptr)](../blob/master/modules/hidapi/hidapi.scm)

Returns the manufacturer string of the specified HID device enumeration.

| Parameter |  Description |
|:--------:|-------------|
|ptr|Enumeration pointer|


### Example
```
> (define e (hid-enumerate 0 0)) 
> (hid-device-info->manufacturer_string e)
"Mitsumi Electric"
```

