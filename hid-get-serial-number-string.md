# [(hid-get-serial-number-string ptr len)](../blob/master/modules/hidapi/hidapi.scm)

Returns the serial number string from the open HID device pointer.

| Parameter |  Description |
|:--------:|-------------|
|ptr|HID device pointer|
|len|Maximum string length|


### Example
```
> (define d (hid-open-path "USB_1050_0120_14300000"))
> (hid-get-serial-number-string d 10)
""
```

