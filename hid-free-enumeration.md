# [(hid-free-enumeration enumeration-object)](../blob/master/modules/hidapi/hidapi.scm)

Free a previously allocated enumeration object.

| Parameter |  Description |
|:--------:|-------------|
|enum-pointer|pointer to enumeration object|


### Example
```
> (hid-enumerate 0 0)
#<hid_dev_info* #5 0x7f80ca8c5d80>
> (hid-free-enumeration #)
```

