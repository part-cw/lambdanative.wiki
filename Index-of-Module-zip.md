# Module: [zip](../blob/master/zip)
The zip module provides minimal bindings for the libzip archive library.
**Note** Only reading is implemented at the moment

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(zip-open fname flags)](zip-open) | open zip archive |
| [(zip-get-num-entries fptr)](zip-get-num-entries) |
| [(zip-name-locate fptr fname flags)](zip-name-locate) |
| [(zip-get-name fptr pos flags)](zip-get-name) |
| [(zip-fopen fname flags)](zip-fopen) |
| [(zip-fopen-index fname flags idx)](zip-fopen-index) |
| [(zip-fread fptr u8vec)](zip-fread) |
| [(zip-fclose fptr)](zip-fclose) |
| [(zip-close fptr)](zip-close) |
| [(zip-discard fptr)](zip-discard) |
| [(zip-dir zipfile)](zip-dir) |
| [(zipentry->u8vector zipfile filename)](zipentry->u8vector) |
| [(zipentry->file zipfile zipfilename . dstfile)](zipentry->file) |
