# Module: [png](../blob/master/modules/png)
The png module provides a wrapper for the libpng image library. It imports and exports Portable Network Graphics (PNG) images to textures and allows the user to take screenshots.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(img->png img fname)](img->png) | Saves an image texture as a PNG file. |
| [(png-width fname)](png-width) | Returns the width of a PNG file. |
| [(png-height fname)](png-height) | Returns the height of a PNG file. |
| [(png-depth fname)](png-depth) | Returns the color depth (bits per pixel) of a PNG file. |
| [(png-stride fname)](png-stride) | Returns the stride (bytes per pixel) of a PNG file. |
| [(png->img fname)](png->img) | Returns a loaded PNG file as an image texture. |
| [(png->texture fname . xargs)](png->texture) | Returns a loaded PNG file as a texture. |
| [(png->u8vector fname . xargs)](png->u8vector) | Returns a loaded PNG file as an u8vector. |
| [(screenshot->png fname)](screenshot->png) | Saves a screenshot to file. |
| [(texture->png t fname)](texture->png) | Saves a texture as a PNG file. |
| [(u8vector->png w h data fname)](u8vector->png) | Saves an u8vector as a PNG file. |
