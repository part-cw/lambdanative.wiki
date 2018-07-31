LambdaNative applications live in the `apps` framework subdirectory.
These are the files that make up an application:

| File | Description |
|-------|-----|
| [main.scm](main.scm) | Application source code, *REQUIRED* |
| [VERSION](VERSION) | Application version number, *REQUIRED* |
| [LIBRARIES](LIBRARIES) | List of library dependencies, *REQUIRED* |
| [MODULES](MODULES) | List of module dependencies, *REQUIRED* |
| [artwork.*](artwork.*) | Application icon, *REQUIRED* for GUI applications |
| [[textures(dir)|textures(dir)]] | Directory of PNG images for OpenGL textures |
| [[sounds(dir)|sounds(dir)]] | Directory of WAV and OGG sounds |
| [FONTS](FONTS) | List of pre-rendered bitmap fonts |
| [STRINGS](STRINGS) | List of pre-rendered strings |
| [EMBED](EMBED) | List of files to embed into the application |
| global-macros.scm | Macros to be visible to entire project code |
