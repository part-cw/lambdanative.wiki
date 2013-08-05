# Module: [rupi](../blob/master/modules/rupi)
The Remote User Programmatic Interface (rupi) allows compressed and encrypted communicate between servers and clients over TCP/IP

**Requires libcrypto** to be listed in the application's **LIBRARIES** file  and **store rupi** in the application's **MODULES** file to work!

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(rupi-client keyidx key addr port)](Function-391) | Creates a rupi client instance |
| [(rupi-cmd rc cmd . args)](Function-439) | Runs a remote UPI command on a rupi server |
| [(rupi-cmd-nowait rc cmd . args)](Function-440) | Sends a remote UPI command to a rupi server without waiting for a response |
| [(rupi-valid? rc)](Function-392) | Test if a rupi-client is valid and can communicate to a rupi server |
| [(rupi-server store keyidx key addr port upiproc)](Function-393) | Create a rupi server instance |
| [(u8vector-setkey-blowfish keyidx vect)](Function-394) | Set a Blowfish encryption key (u8vector) |
| [(u8vector-encrypt-blowfish keyidx vect)](Function-395) | Encrypt a u8vector using Blowfish  |
| [(u8vector-decrypt-blowfish keyidx vect)](Function-396) | Decrypts a u8vector using Blowfish |