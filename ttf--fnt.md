# [(ttf->fnt fname pointsize . glyphlist)](../blob/master/modules/ttf/ttf.scm)
ttf->fnt returns a scheme font for runtime use.

|Parameter | Description |
|:--------:|-------------|
| fname | TTF file name |
| pointsize | Font size to build |
| _glyphlist_ | Optional: List of characters to render |

### Example
Example 1: Render a font at runtime and display some text made with it on the screen.

    (define my-fnt (ttf->fnt "fonts/cmss.ttf" 30))
    (glgui-label gui 50 50 100 30 "This is a 30pt font test!" my-fnt White)