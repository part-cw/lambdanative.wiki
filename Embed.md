The `EMBED` file is an optional list of files in the application directory to be embedded into the application binary. These files will be extracted into the system directory when the application is first run on the target device. Subsequent runs will not overwrite the files. For example, this makes it possible to transfer default configuration data, databases etc. In particular, embedding circumvents problems accessing resource files on Android, where normal apk resources are located inside a zip archive.

For example, an EMBED file with the content
```
config/settings config/database
```
will pack the files `config/settings` and `config/database` in the app directory into the app. After launch on the target device, the `settings` and `database` files will appear in a `config` subfolder of the system directory, as reported by the `(system-directory)` call.

_Note:_ The files listed in EMBED will be converted to embed.scm. To use the EMBED file, you must include the following in your app main.scm.

```
(include "embed.scm")
```