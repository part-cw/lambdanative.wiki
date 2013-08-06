# Module: [serial](../blob/master/modules/serial)
Module serial provides cross platform rs232 (serial) bindings. This implementation assumes that the communication flow control is completely controlled by the external device, which is the case with most instruments.

**Note**: Android USB requires usb-serial-for-android library, which is not included here as it's LGPL. All serial functions are handled in JNI so nothing declared here. (However, two callbacks the other way around are needed if used.)

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(rs232-open devname baudrate bitsize parity stopbits)](Function-441) | Open the RS232 serial port | 
| [(rs232-open-file filepath)](Function-441) | Open from a file instead of a serial port |
| [(serial-close port)](Function-442) | Close the RS232 serial port |
| [(serial-readchar port)](Function-443) |  Reads character from RS232 device |
| [(serial-writechar port char)](Function-444) | Write a character to RS232 device | 
| [(serial-flush port)](Function-445) | Flush RS232 device communication port |
| [(serial-error)](Function-446) | _(For Android)_ Returns if a serial error has occurred |
| [(serial-timeout)](Function-447) | _(For Android)_ Returns if a serial timeout has occurred |
| [(serial-try devname baudrate databits parity stopbits testproc)](Function-426) | Attempt to open the serial port with given settings. |
| [(serial-tryfile filepath)](Function-427) | Attempt to open the serial port with a file |
| [(serial-autodetect devname testproc)](Function-428) | Attempt at auto detecting RS232 device |
| [(serial-cache-setup dev char1 char2)](Function-429) | RS232 serial cache, which buffers data patterns starting with char1 and ending with char2 |
| [(serial-cache-clear dev)](Function-430) | Clear RS232 device serial port cache
 |
| [(serial-cache-read dev . hook)](Function-431) | Read data from RS232 serial cache |