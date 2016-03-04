# [(hid-device-info->product_id ptr)](../blob/master/modules/hidapi/hidapi.scm)

Returns the product ID from the specified HID device enumeration.

| Parameter |  Description |
|:--------:|-------------|
|ptr|Enumeration pointer|


### Example
```
> (define e (hid-enumerate 0 0))
> (hid-device-info->product_id e)
772
```

