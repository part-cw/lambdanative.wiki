# Module: [ln_glcore](../blob/master/modules/ln_glcore)
The module ln_glcore provides the an absolutely minimal OpenGL (ES) interface for rendering gui elements. This module is **REQUIRED** for any application with a GUI.

_Note_: **Unless you are developing new widgets with special features, you will never need to modify or even look at this code.** The only exceptions are gltrace related functions, which are used in combination when a glgui-trace widget is setup and updated.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(make-gltrace w h mode vmin vmax vlo vhi)](Function-285) | Make a graphical data trace |
| [(gltrace-add t val)](Function-286) | Add a new data point to a trace |
| [_(gltrace-draw t x y w h)_](Function-287) | **Deprecated** Draws a trace on a gui, use `glgui-draw` widget instead |
| [(gltrace-update t)](Function-288) | Update a trace |
| [(glOrtho arg1 arg2 arg3 arg4 arg5 arg6)](Function-256) | _placeholder, please help expand!_ |
| [(glColor4f a b c d)](Function-257) | _placeholder, please help expand!_ |
| [(glTranslatef a b c)](Function-258) | _placeholder, please help expand!_ |
| [(glScalef a b c)](Function-259) | _placeholder, please help expand!_ |
| [(glRotatef a b c d)](Function-260) | _placeholder, please help expand!_ |
| [(glVertexPointer arg1 arg2 arg3 arg4)](Function-261) | _placeholder, please help expand!_ |
| [(glColorPointer arg1 arg2 arg3 arg4)](Function-262) | _placeholder, please help expand!_ |
| [(glTexCoordPointer arg1 arg2 arg3 arg4)](Function-263) | _placeholder, please help expand!_ |
| [(glGenTextures arg1 arg2)](Function-264) | _placeholder, please help expand!_ |
| [(glDeleteTextures arg1 arg2)](Function-265) | _placeholder, please help expand!_ |
| [(glTexImage2D arg1 arg2 arg3 arg4 arg5 arg6 arg7 arg8 arg9)](Function-266) | _placeholder, please help expand!_ |
| [(glTexSubImage2D arg1 arg2 arg3 arg4 arg5 arg6 arg7 arg8 arg9)](Function-267) | _placeholder, please help expand!_ |
| [_(glCoreInit)_](Function-268) | OpenGL initialization. Happens automatically in [ln_glgui](Index-of-Module-ln_glgui) |
| [(glCoreColor c)](Function-269) | _placeholder, please help expand!_ |
| [(glCoreBegin type)](Function-270) | _placeholder, please help expand!_ |
| [(glCoreEnd)](Function-271) | Simulates an OpenGL `end` call |
| [(glCoreVertex2f x0 y0 . xtra)](Function-272) | _placeholder, please help expand!_ |
| [(glCoreTextureCreate w h data . aux)](Function-273) | _placeholder, please help expand!_ |
| [(glCoreTextureWidth t)](Function-274) | _placeholder, please help expand!_ |
| [(glCoreTextureHeight t)](Function-275) | _placeholder, please help expand!_ |
| [(glCoreTextureData t)](Function-276) | _placeholder, please help expand!_ |
| [(glCoreClipPush . coords)](Function-277) | _placeholder, please help expand!_ |
| [(glCoreTextureDraw x y w0 h0 t x1 y1 x2 y2 r . colors)](Function-278) | Draws a rectangular texture with support for basic clipping |
| [(glCoreTexturePolygonDraw _cx _cy points t _r)](Function-279) | _placeholder, please help expand!_ |
| [(glCoreTextureUpdate t)](Function-280) | _placeholder, please help expand!_ |
| [(_glCoreTextureBind t)](Function-281) | _placeholder, please help expand!_ |
| [(_glCoreTextureInit t)](Function-282) | _placeholder, please help expand!_ |
| [(_glCoreTextureReset t)](Function-283) | _placeholder, please help expand!_ |
| [(glCoreTextureReset)](Function-284) | _placeholder, please help expand!_ |
