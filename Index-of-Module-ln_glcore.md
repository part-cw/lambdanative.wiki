# Module: [ln_glcore](../blob/master/modules/ln_glcore)
The module ln_glcore provides the an absolutely minimal OpenGL (ES) interface for rendering gui elements. This module is **REQUIRED** for any application with a GUI.

_Note_: **Unless you are developing new widgets with special features, you will never need to modify or even look at this code.** The only exceptions are gltrace related functions, which are used in combination when a glgui-trace widget is setup and updated.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(make-gltrace w h mode vmin vmax vlo vhi)](Function-285) | Make a graphical data trace |
| [(gltrace-add t val)](Function-286) | Add a new data point to a trace |
| [_(gltrace-draw t x y w h)_](Function-287) | **Deprecated** Draws a trace on a gui, use `glgui-draw` widget instead |
| [(gltrace-rescale t vmin vmax)](Function-552) | Update the scaling of a gltrace |
| [(gltrace-update t)](Function-288) | Update a trace |
| [(glOrtho left right bottom top near far)](Function-256) | Transformation that produces a parallel projection |
| [(glColor4f r g b a)](Function-257) | Sets a new floating point four-valued RGBA color |
| [(glTranslatef x y z)](Function-258) | Produces a translation by xyz |
| [(glScalef x y z)](Function-259) | Produces a nonuniform scaling along xyz axes |
| [(glRotatef a x y z)](Function-260) | Produces a rotation of angle degrees around xyz |
| [(glVertexPointer size type stride pointer)](Function-261) | Define an array of vertex data |
| [(glColorPointer size type stride pointer)](Function-262) |  Define an array of colors |
| [(glTexCoordPointer size type stride pointer)](Function-263) | Define an array of texture coordinates |
| [(glGenTextures n textures)](Function-264) | Generates texture names |
| [(glDeleteTextures n textures)](Function-265) | Delete named textures |
| [(glTexImage2D target level internalFormat width height border format type data)](Function-266) | Specify a two-dimensional texture image |
| [(glTexSubImage2D target level internalFormat width height border format type data)](Function-267) | Specify a two-dimensional texture subimage |
| [(glLineWidth width)](Function-308) | Specify the width of rasterized lines |
| [(glDepthMask flag)](Function-519) | Enables writing into the depth buffer (for 3D use) |
| [(glCullFace mode)](Function-520) | Determines which facets can be culled (for 3D use) |
| [(glFrustum left right bottom top nearVal farVal)](Function-521) | Multiplies the current matrix by a perspective matrix (for 3D use) |
| [(glLoadIdentity)](Function-153) | Replace the current matrix with the identity matrix |
| [(glClear mask)](Function-154) | Clear buffers to preset values  |
| [(glClearColor r g b a)](Function-155) | Specify clear values for the color buffers |
| [(glMatrixMode mode)](Function-156) | Specify which matrix is the current matrix |
| [(glPushMatrix)](Function-157) | Push the current matrix stack |
| [(glPopMatrix)](Function-158) | Pop the current matrix stack |
| [(glEnable cap)](Function-159) | Enable server-side GL capabilities |
| [(glDisable cap)](Function-160) | Disable server-side GL capabilities |
| [(glBlendFunc sfactor dfactor)](Function-161) | Specify pixel arithmetic |
| [(glEnableClientState cap)](Function-162) | Enable client-side capability |
| [(glDisableClientState cap)](Function-163) | Disable client-side capability |
| [(glDrawArrays mode first count)](Function-164) | Render primitives from array data |
| [(glBindTexture target texture)](Function-165) | Bind a named texture to a texturing target |
| [(glTexParameteri target pname param)](Function-166) | Set texture parameters |
| [_(glCoreInit)_](Function-268) | OpenGL initialization. Happens automatically in [ln_glgui](Index-of-Module-ln_glgui) |
| [(glCoreColor c)](Function-269) | Set a texture color |
| [(glCore-registerhook h)](Function-522) | Registers a custom OpenGL hook to be rendered (for 3D use) |
| [(glCoreBegin type)](Function-270) | Simulates an OpenGL `begin` call |
| [(glCoreEnd)](Function-271) | Simulates an OpenGL `end` call |
| [(glCoreVertex2f x0 y0 . xtra)](Function-272) | Simulate OpenGL `vertex` call |
| [(glCoreVertex3f x0 y0 z0 . xtra)](Function-523) | Simulate OpenGL 3D `vertex` call |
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