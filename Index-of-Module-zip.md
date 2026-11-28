# Module: [zip](../blob/master/zip)
The zip module provides minimal bindings for the libzip archive library.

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
| [(zip-source-file fptr fname start len)](zip-source-file) | create zip data source from file |
| [(zip-source-buffer fptr u8vec)](zip-source-buffer) | create zip data source from u8vector |
| [(zip-source-free sptr)](zip-source-free) | free zip data source |
| [(zip-file-add fptr fname sptr flags)](zip-file-add) | add file to zip archive |
| [(zip-dir-add fptr dirname flags)](zip-dir-add) | add directory to zip archive |
| [(zip-delete fptr idx)](zip-delete) | delete entry from zip archive by index |
| [(file->zip zipfile srcfile . arcname)](file->zip) | Add or overwrite a file in a zip archive |
| [(u8vector->zip zipfile u8vec arcname)](u8vector->zip) | Add or overwrite a u8vector buffer in a zip archive |
| [(zip-list->zip zipfile filelist)](zip-list->zip) | Archive a list of files into a zip archive |
| [(dir->zip zipfile srcdir . prefix)](dir->zip) | Recursively archive a directory into a zip archive |

