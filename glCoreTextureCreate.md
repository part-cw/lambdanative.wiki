# [(glCoreTextureCreate w h data . aux)](../blob/master/modules/ln_glcore/glcore.scm)
glCoreTextureCreate creates a new texture. The size of data in relation to w*h determines if the texture will be an alpha channel, RGB colors, or RGBA colors+alpha.

|Parameter | Description |
|:--------:|-------------|
| w | Texture width |
| h | Texture height |
| data | u8vector with data points. |
| _aux_ | Optional: Used if GL_CLAMP is not desired |

### Example
Example 1: The definition of glgui:box - a 4x4 full opacity texture.

    (define glgui:box (glCoreTextureCreate 4 4 (make-u8vector 16 #xff)))
