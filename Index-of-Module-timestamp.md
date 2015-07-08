# Module: [timestamp](../blob/master/modules/timestamp)
Provides support for trusted timestamping [(RFC 3161)](https://tools.ietf.org/html/rfc3161). See [https://en.wikipedia.org/wiki/Trusted_timestamping](https://en.wikipedia.org/wiki/Trusted_timestamping) for examples.

_Note:_ The default Time Stamp Authority (TSA) server used here is run by the German National Research and Education Network ([DFN](https://www.dfn.de/en/)), which doesn't allow commercial use. See [https://www.pki.dfn.de/zeitstempeldienst/](https://www.pki.dfn.de/zeitstempeldienst/). You can easily switch to a different provider using `(timestamp-host-set! hostname)` and `(timestamp-url-set! url)`

| Primary Functions | Short Description |
|--------|-------------------|
| [(timestamp-gettimestamp filename)](timestamp-gettimestamp) | Obtain trusted timestamp for given file |
| [(timestamp-verify hash tsr cafile)](timestamp-verify) | Verify a trusted timestamp |
| [(timestamp-host-set! hostname)](timestamp-host-set!) | Change the time stamping authority server name |
| [(timestamp-url-set! url)](timestamp-url-set!) | Change the time stamping authority URL |

| Additional Functions | Short Description |
|--------|-------------------|
| [(timestamp-tsq-generate filename)](timestamp-tsq-generate) | Generate a timestamp request |
| [(timestamp-tsq-save filename tsp)](timestamp-tsq-save) | Save timestamp request to file |
| [(timestamp-tsq-load filename)](timestamp-tsq-load) | Load timestamp request from file |
| [(timestamp-tsq-getversion tsq)](timestamp-tsq-getversion) | Get version of timestamp request |
| [(timestamp-tsq-getpolicy tsq)](timestamp-tsq-getpolicy) | Get policy of timestamp request |
| [(timestamp-tsq-getnonce tsq)](timestamp-tsq-getnonce) | Get nonce of timestamp request |
| [(timestamp-tsq-getmessage tsq)](timestamp-tsq-getmessage) | Get message imprint (file hash) of timestamp request |
| [(timestamp-tsr-request tsq)](timestamp-tsr-request) | Submit timestamp request to server to get timestamp response |
| [(timestamp-tsr-save filename tsr)](timestamp-tsr-save) | Save timestamp response to file |
| [(timestamp-tsr-load filename)](timestamp-tsr-load) | Load timestamp response from file |
| [(timestamp-tsr-getstatus tsr)](timestamp-tsr-getstatus) | Get timestamp response status |
| [(timestamp-tsr-granted? tsr)](timestamp-tsr-granted?) | Check if timestamp response was granted |
| [(timestamp-tsr-getstatusstr tsr)](timestamp-tsr-getstatusstr) | Get timestamp response status string |
| [(timestamp-tsr-getpolicy tsr)](timestamp-tsr-getpolicy) | Get timestamp response policy |
| [(timestamp-tsr-getmessage tsr)](timestamp-tsr-getmessage) | Get timestamp response message imprint (file hash) |
| [(timestamp-tsr-getserial tsr)](timestamp-tsr-getserial) | Get timestamp response serial number (from TSA) |
| [(timestamp-tsr-getgentimestr tsr)](timestamp-tsr-getgentimestr) |  Get timestamp response generation time string |
| [(timestamp-tsr-getepoch tsr)](timestamp-tsr-getepoch) | Get timestamp response generation epoch |
| [(timestamp-tsr-getaccuracy tsr)](timestamp-tsr-getaccuracy) | Get timestamp response generation time accuracy |
| [(timestamp-tsr-getordering tsr)](timestamp-tsr-getordering) | Get timestamp response serial number ordering |
| [(timestamp-tsr-getnonce tsr)](timestamp-tsr-getnonce) | Get timestamp response nonce |
| [(timestamp-tsr-gettsa tsr)](timestamp-tsr-gettsa) | Get timestamp response TSA section |
| [(sha256sum filename)](sha256sum) | Calculate the SHA-256 hash for a file |
| [(sha512sum filename)](sha512sum) | Calculate the SHA-512 hash for a file |
| [(sha1sum filename)](sha1sum) | Calculate the SHA-1 hash for a file |
| [(shasum filename)](sha1sum) | Calculate the SHA-1 hash for a file |