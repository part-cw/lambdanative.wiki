# Module: [serial](../blob/master/modules/serial)
Module serial provides cross platform rs232 (serial) bindings. This implementation assumes that the communication flow control is completely controlled by the external device, which is the case with most instruments.

**Note**: Android USB requires the [usb-serial-for-android](../blob/master/libraries/usb-serial-for-android) library to be included in the applications `LIBRARIES` file. It uses [https://code.google.com/p/usb-serial-for-android/](https://code.google.com/p/usb-serial-for-android/).

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(detect-usb-serial)](detect-usb-serial) | Return usb-serial converter name on unix-like OS |
| [(serial-close dev)](serial-close) | Close the RS232 serial port |
| [(serial-readchar dev)](serial-readchar) |  Reads character from RS232 device |
| [(serial-writechar dev char)](serial-writechar) | Write a character to RS232 device | 
| [(serial-flush dev)](serial-flush) | Flush RS232 device communication port |
| [(serial-error)](serial-error) | _(For Android)_ Returns if a serial error has occurred |
| [(serial-timeout)](serial-timeout) | _(For Android)_ Returns if a serial timeout has occurred |
| [(serial-try devname baudrate databits parity stopbits testproc)](serial-try) | Attempt to open the serial port with given settings |
| [(serial-tryfile filepath)](serial-tryfile) | Attempt to open the serial port with a file |
| [(serial-autodetect devname testproc)](serial-autodetect) | Attempt at auto detecting RS232 device |
| [(serial-cache-setup dev char1 char2)](serial-cache-setup) | RS232 serial cache, which buffers data patterns starting with char1 and ending with char2 |
| [(serial-cache-clear dev)](serial-cache-clear) | Clear RS232 device serial port cache |
| [(serial-cache-read dev . hook)](serial-cache-read) | Read data from RS232 serial cache |
