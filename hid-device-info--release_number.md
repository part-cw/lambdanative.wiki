# [(hid-device-info->release_number ptr)](../blob/master/modules/hidapi/hidapi.scm)

Returns the release number from the specified HID device enumeration.

| Parameter |  Description |
|:--------:|-------------|
|ptr|Enumeration pointer|


### Example
```
> (define e (hid-enumerate 0 0))
> (hid-device-info->release_number e)
0
```

