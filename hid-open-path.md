# [(hid-open-path path)](../blob/master/modules/hidapi/hidapi.scm)

Opens a HID device with the specified path.

| Parameter |  Description |
|:--------:|-------------|
|path|HID device path|


### Example
```
> (define d (hid-open-path "USB_1050_0120_14300000"))
> (hid-error d)
#f
> (hid-close d)
```

