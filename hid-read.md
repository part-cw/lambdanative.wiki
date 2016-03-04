# [(hid-read ptr u8v)](../blob/master/modules/hidapi/hidapi.scm)

Reads data from the specified open HID device.

| Parameter |  Description |
|:--------:|-------------|
|ptr|HID device pointer|
|u8v|Read buffer|


### Example
```
> (define d (hid-open-path "USB_1050_0120_14300000"))
> (hid-read d (make-u8vector 100))
0
```

