# [(hid-enumerate vendor-id product-id)](../blob/master/modules/hidapi/hidapi.scm)

Returns a pointer to first HID enumeration object. If id's are zero, all HID devices are enumerated.

| Parameter |  Description |
|:--------:|-------------|
|vendor-id|unsigned integer ID|
|product-id|unsigned integer ID|


### Example
```
> (hid-enumerate 0 0)
#<hid_dev_info* #5 0x7f80ca8c5d80>
```

