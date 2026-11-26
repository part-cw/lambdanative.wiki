# Module: [config](../blob/master/modules/config)

The config module provides information about the application version, name, directory and other configuration related details. This module is **REQUIRED** for most if not all applications.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(system-pathseparator)](system-pathseparator) | Returns the platform path separator |
| [(system-directory)](system-directory) | Returns the applications working directory |
| [(system-appdirectory)](system-appdirectory) | Returns iOS application directory |
| [(system-shareddirectory)](system-shareddirectory) | Returns folder for files meant to be exchanged with the user or companion apps |
| [(system-platform)](system-platform) | Returns platform OS identifier |
| [(system-appname)](system-appname) | Returns application name |
| [(system-appversion)](system-appversion) | Returns application version string |
| [(system-cmdarg)](system-cmdarg) | Returns first command line argument, if available |
| [(system-cmdargv n)](system-cmdargv) | Returns the nth command line argument, if available |
| [(system-cmdargc)](system-cmdargc) | Returns the number of command line arguments |
| [(system-buildhash)](system-buildhash) | Returns the compile time git hash of all frameworks |
| [(system-buildepoch)](system-buildepoch) | Returns the compile time unix timestamp |
| [(system-builddate)](system-builddate) | Returns a compile time date string |
| [(system-builddatetime)](system-builddatetime) | Returns a compile time date and time string |
