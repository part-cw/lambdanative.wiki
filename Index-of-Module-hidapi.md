# Module: [hidapi](../blob/master/modules/hidapi)

Provides functions for communicating with USB and Bluetooth HID devices

### Functions in this module:

| Function | Short Description |
|----------|-------------------|
| [(hid-close ptr)](hid-close) | Close a HID device |
| [(hid-device-info->interface_number ptr)](hid-device-info--interface_number) | Return the interface number |
| [(hid-device-info->manufacturer_string ptr)](hid-device-info--manufacturer_string) | Return the manufacturer string |
| [(hid-device-info->next ptr)](hid-device-info--next) | Return next enumeration |
| [(hid-device-info->path ptr)](hid-device-info--path) | Return the path |
| [(hid-device-info->product_id ptr)](hid-device-info--product_id) | Return the product ID |
| [(hid-device-info->product_string ptr)](hid-device-info--product_string) | Return the product string |
| [(hid-device-info->release_number ptr)](hid-device-info--release_number) | Return release number |
| [(hid-device-info->serial_number ptr)](hid-device-info--serial_number) | Return serial number |
| [(hid-device-info->usage ptr)](hid-device-info--usage) | Return usage |
| [(hid-device-info->usage_page ptr)](hid-device-info--usage_page) | Return usage page |
| [(hid-device-info->vendor_id ptr)](hid-device-info--vendor_id) | Return vendor id |
| [(hid-device-list)](hid-device-list) | Return list of HID devices |
| [(hid-enumerate vendor-id product-id)](hid-enumerate) | Enumerate HID devices |
| [(hid-error ptr)](hid-error) | Return last error |
| [(hid-free-enumeration enumeration-object)](hid-free-enumeration) | Free enumeration object |
| [(hid-get-feature-report ptr len)](hid-get-feature-report) | Returns feature report |
| [(hid-get-indexed-string ptr idx len)](hid-get-indexed-string) | Get an indexed string |
| [(hid-get-manufacturer-string ptr len)](hid-get-manufacturer-string) | Return manufacturer string |
| [(hid-get-product-string ptr len)](hid-get-product-string) | Returns product string |
| [(hid-get-serial-number-string ptr len)](hid-get-serial-number-string) | Returns serial number |
| [(hid-open vid pid serno)](hid-open) | Open a HID device |
| [(hid-open-path path)](hid-open-path) | Open a HID device |
| [(hid-read ptr u8v)](hid-read) | Read data from device |
| [(hid-read-timeout ptr u8v timeout)](hid-read-timeout) | Read data from device with timeout |
| [(hid-send-feature-report ptr u8v)](hid-send-feature-report) | Send feature report |
| [(hid-set-nonblocking ptr flag)](hid-set-nonblocking) | Set nonblocking flag |
| [(hid-write ptr u8v)](hid-write) | Write data to device |

