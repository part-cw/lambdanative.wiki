The `textures` directory contains PNG files to be converted into OpenGL textures. The textures are automatically padded to powers of two to satisfy GPU requirements. Some GPUs will not display textures larger than 1024x1024, so images should be smaller or equal to this in size. The texture converter will process RGBA/RGB/Grayscale PNGs into RGBA/RGB/Alpha textures, respectively. Smaller alpha textures have the smallest rendering overhead.

Textures are accessible as "<png name>.img" in the application. For example, the `splash.png` can be referenced as `splash.img` in the code.
