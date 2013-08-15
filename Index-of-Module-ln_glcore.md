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
| [(glOrtho left right bottom top near far)](Function-256) | Transformation that produces a parallel projection |
| [(glColor4f r g b a)](Function-257) | Sets a new floating point four-valued RGBA color |
| [(glTranslatef x y z)](Function-258) | Produces a translation by xyz |
| [(glScalef x y z)](Function-259) | Produces a nonuniform scaling along xyz axes |
| [(glRotatef a x y z)](Function-260) | Produces a rotation of angle degrees around xyz |
| [(glVertexPointer arg1 arg2 arg3 arg4)](Function-261) | _placeholder, please help expand!_ |
| [(glColorPointer arg1 arg2 arg3 arg4)](Function-262) | _placeholder, please help expand!_ |
| [(glTexCoordPointer arg1 arg2 arg3 arg4)](Function-263) | _placeholder, please help expand!_ |
| [(glGenTextures arg1 arg2)](Function-264) | _placeholder, please help expand!_ |
| [(glDeleteTextures arg1 arg2)](Function-265) | _placeholder, please help expand!_ |
| [(glTexImage2D arg1 arg2 arg3 arg4 arg5 arg6 arg7 arg8 arg9)](Function-266) | _placeholder, please help expand!_ |
| [(glTexSubImage2D arg1 arg2 arg3 arg4 arg5 arg6 arg7 arg8 arg9)](Function-267) | _placeholder, please help expand!_ |
| [_(glCoreInit)_](Function-268) | OpenGL initialization. Happens automatically in [ln_glgui](Index-of-Module-ln_glgui) |
| [(glCoreColor c)](Function-269) | Set a texture color |
| [(glCoreBegin type)](Function-270) | Simulates an OpenGL `begin` call |
| [(glCoreEnd)](Function-271) | Simulates an OpenGL `end` call |
| [(glCoreVertex2f x0 y0 . xtra)](Function-272) | Simulate OpenGL `vertex` call |
| [(glCoreTextureCreate w h data . aux)](Function-273) | Creates a texture |
| [(glCoreTextureWidth t)](Function-274) | Returns the texture width |
| [(glCoreTextureHeight t)](Function-275) | Returns the texture height |
| [(glCoreTextureData t)](Function-276) | Returns texture data |
| [(glCoreClipPush . coords)](Function-277) | Manages a clip stack to crop textures |
| [(glCoreTextureDraw x y w0 h0 t x1 y1 x2 y2 r . colors)](Function-278) | Draws a rectangular texture with support for basic clipping |
| [(glCoreTexturePolygonDraw _cx _cy points t _r)](Function-279) | Draws a polygon shaped texture made of triangles |
| [(glCoreTextureUpdate t)](Function-280) | Updates texture data (for dynamic textures) |
| [(_glCoreTextureBind t)](Function-281) | Bind a texture |
| [(_glCoreTextureInit t)](Function-282) | Initialize a texture |
| [(_glCoreTextureReset t)](Function-283) | Reset/clears a texture entry |
| [(glCoreTextureReset)](Function-284) | Clear all textures |