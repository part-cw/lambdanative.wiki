# Module: [httpsclient](../blob/master/modules/httpsclient)
The module httpsclient provides minimal code to establish https connectivity as a client. this does not support multiple concurrent connections! It is currently used in the [redcap](Index-of-Module-redcap) module and pushnotification module.

**Requires** both **libcrypto** and **libssl** to be listed in the apps's **LIBRARIES** file to work!

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(httpsclient-open host . port)](httpsclient-open) | Establish a connection to an https server |
| [(httpsclient-key-open host certchain key password . port)](httpsclient-key-open) | Establish a connection to an https server using a certificate for authentication |
| [(httpsclient-send buf)](httpsclient-send) | Send u8vector data to https server |
| [(httpsclient-set-chain certchain)](httpsclient-set-chain) | Specify the certificate chain to be verified |
| [(httpsclient-recv buf)](httpsclient-recv) | Receive u8vector data from https server |
| [(httpsclient-recv-reentrant buf)](httpsclient-recv-reentrant) | Continously retries to receive u8vector data from https server if an SSL error is encountered |
| [(httpsclient-close)](httpsclient-close) | Close the connection to the https server |
| [(httpsclient-test host src)](httpsclient-test) | Make a simple https GET request and dumps the response  |
