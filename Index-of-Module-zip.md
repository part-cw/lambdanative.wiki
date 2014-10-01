# Module: [zip](../blob/master/zip)
The zip module provides minimal bindings for the libzip archive library.

**Note** Only reading is implemented at the moment

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(zip-open fname flags)](zip-open) | open zip archive |
| [(zip-get-num-entries fptr)](zip-get-num-entries) | get number of files in archive |
| [(zip-name-locate fptr fname flags)](zip-name-locate) | get index of file by name |
| [(zip-get-name fptr pos flags)](zip-get-name) | get name of file by index |
| [(zip-fopen fname idx flags)](zip-fopen) | open file in zip archive for reading | 
| [(zip-fopen-index fname flags idx)](zip-fopen-index) | open file in zip archive for reading |
| [(zip-fread fptr u8vec)](zip-fread) | read from file |
| [(zip-fclose fptr idx)](zip-fclose) | close file in zip archive | 
| [(zip-close fptr flags)](zip-close) | close zip archive |
| [(zip-discard fptr)](zip-discard) | close zip archive and discard changes |
| [(zip-dir zipfile)](zip-dir) | Get list of files in zip archive | 
| [(zipentry->u8vector zipfile filename)](zipentry->u8vector) | Load contents of file in zip archive as u8vector | 
| [(zipentry->file zipfile zipfilename . dstfile)](zipentry->file) | Extract file from zip archive | 
