# Module: [rupi](../blob/master/modules/rupi)
The Remote User Programmatic Interface (rupi) allows compressed and encrypted communicate between servers and clients over TCP/IP

**Requires libcrypto** to be listed in the application's **LIBRARIES** file  and **store rupi** in the application's **MODULES** file to work!

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(rupi-client keyidx key addr port)](rupi-client) | Creates a rupi client instance |
| [(rupi-cmd rc cmd . args)](rupi-cmd) | Runs a remote UPI command on a rupi server |
| [(rupi-cmd-shortwait rc cmd . args)](rupi-cmd-shortwait) | Runs a remote UPI command on a rupi server but only briefly waits for response|
| [(rupi-cmd-nowait rc cmd . args)](rupi-cmd-nowait) | Sends a remote UPI command to a rupi server without waiting for a response |
| [(rupi-valid? rc)](rupi-valid?) | Test if a rupi-client is valid and can communicate to a rupi server |
| [(rupi-server store keyidx key addr port upiproc)](rupi-server) | Create a rupi server instance |
| [(u8vector-setkey-blowfish keyidx vect)](u8vector-setkey-blowfish) | Set a Blowfish encryption key (u8vector) |
| [(u8vector-encrypt-blowfish keyidx vect)](u8vector-encrypt-blowfish) | Encrypt a u8vector using Blowfish  |
| [(u8vector-decrypt-blowfish keyidx vect)](u8vector-decrypt-blowfish) | Decrypts a u8vector using Blowfish |
