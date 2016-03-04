# [(hid-device-info->next ptr)](../blob/master/modules/hidapi/hidapi.scm)

Returns a pointer to the next enumeration pointer, or #f.

| Parameter |  Description |
|:--------:|-------------|
|ptr|Enumeration pointer|


### Example
```
> (define e (hid-enumerate 0 0))
> (hid-device-info->next e)
#<hid_dev_info* #8 0x7f80ca8c5aa0>
```

