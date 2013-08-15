# [(glOrtho arg1 arg2 arg3 arg4 arg5 arg6)](../blob/master/modules/ln_glcore/glcore-ffi.scm)
glOrtho describes a transformation that produces a parallel projection.

**Note**: glOrtho is different in OpenGL and GLES. Why???

|Parameter | Description |
|:--------:|-------------|
| arg1 | Left clipping plane |
| arg2 | Right clipping plane |
| arg3 | Bottom clipping plane |
| arg4 | Top clipping plane |
| arg5 | Nearer clipping plane |
| arg6 | Farther clipping plane |

### Example
Example 1: From [modules/ln_glcore/glcore.scm](../blob/master/modules/ln_glcore/glcore.scm):

    (define (glCoreInit)
      (if glCore:needsinit (begin
        (glCoreTextureReset)
        (glClearColor 0. 0. 0. 0.)
        (glMatrixMode GL_PROJECTION)
        (glLoadIdentity)
        (glOrtho 0. (flo app:width) 0. (flo app:height) -1. 1.)
        ;; Many more here
      )))