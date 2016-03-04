# [(hid-close ptr)](../blob/master/modules/hidapi/hidapi.scm)

Closes a HID device descriptor.

| Parameter |  Description |
|:--------:|-------------|
|ptr|Pointer to open device|


### Example
```
> (define d (hid-open-path "USB_1050_0120_14300000"))
> (hid-close d)
```

