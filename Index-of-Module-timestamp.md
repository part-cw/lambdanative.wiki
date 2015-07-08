# Module: [timestamp](../blob/master/modules/timestamp)
Provides support for trusted timestamping [(RFC 3161)](https://tools.ietf.org/html/rfc3161). See [https://en.wikipedia.org/wiki/Trusted_timestamping](https://en.wikipedia.org/wiki/Trusted_timestamping) for examples.

_Note:_ The default server declared here is run by the German National Research and Education Network ([DFN](https://www.dfn.de/en/)), which doesn't allow commercial use. See [https://www.pki.dfn.de/zeitstempeldienst/](https://www.pki.dfn.de/zeitstempeldienst/). You can easily switch to a different provider using `(timestamp-host-set! hostname)` and `(timestamp-url-set! url)`

| Primary Functions | Short Description |
|--------|-------------------|
| [(timestamp-gettimestamp filename)](timestamp-gettimestamp) | Obtain trusted timestamp for given file |
| [(timestamp-verify hash tsr cafile)](timestamp-verify) | Verify a trusted timestamp |
| [(timestamp-host-set! hostname)](timestamp-host-set!) | Change the time stamping authority server name |
| [(timestamp-url-set! url)](timestamp-url-set!) | Change the time stamping authority URL |

| Additional Functions | Short Description |
|--------|-------------------|
| [(timestamp-tsq-generate filename)](timestamp-tsq-generate) | |
| [(timestamp-tsq-save filename tsp)](timestamp-tsq-save) | |
| [(timestamp-tsq-load filename)](timestamp-tsq-load) | |
| [(timestamp-tsq-getversion tsq)](timestamp-tsq-getversion) | |
| [(timestamp-tsq-getpolicy tsq)](timestamp-tsq-getpolicy) | |
| [(timestamp-tsq-getnonce tsq)](timestamp-tsq-getnonce) | |
| [(timestamp-tsq-getmessage tsq)](timestamp-tsq-getmessage) | |
| [(timestamp-tsr-request tsq)](timestamp-tsr-request) | |
| [(timestamp-tsr-save filename tsr)](timestamp-tsr-save) | |
| [(timestamp-tsr-load filename)](timestamp-tsr-load) | |
| [(timestamp-tsr-getstatus tsr)](timestamp-tsr-getstatus) | |
| [(timestamp-tsr-granted? tsr)](timestamp-tsr-granted?) | |
| [(timestamp-tsr-getstatusstr tsr)](timestamp-tsr-getstatusstr) | |
| [(timestamp-tsr-getpolicy tsr)](timestamp-tsr-getpolicy) | |
| [(timestamp-tsr-getmessage tsr)](timestamp-tsr-getmessage) | |
| [(timestamp-tsr-getserial tsr)](timestamp-tsr-getserial) | |
| [(timestamp-tsr-getgentimestr tsr)](timestamp-tsr-getgentimestr) | |
| [(timestamp-tsr-getepoch tsr)](timestamp-tsr-getepoch) | |
| [(timestamp-tsr-getaccuracy tsr)](timestamp-tsr-getaccuracy) | |
| [(timestamp-tsr-getordering tsr)](timestamp-tsr-getordering) | |
| [(timestamp-tsr-getnonce tsr)](timestamp-tsr-getnonce) | |
| [(timestamp-tsr-gettsa tsr)](timestamp-tsr-gettsa) | |
| [(sha256sum filename)](sha256sum) | Calculate the SHA-256 hash for a file |
| [(sha512sum filename)](sha512sum) | Calculate the SHA-512 hash for a file |
| [(sha1sum filename)](sha1sum) | Calculate the SHA-1 hash for a file |
| [(shasum filename)](sha1sum) | Calculate the SHA-1 hash for a file |