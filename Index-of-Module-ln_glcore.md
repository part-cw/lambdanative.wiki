# Module: [ln_glcore](../blob/master/modules/ln_glcore)
The module ln_glcore provides the an absolutely minimal OpenGL (ES) interface for rendering gui elements. This module is **REQUIRED** for any application with a GUI.

_Note_: **Unless you are developing new widgets with special features, you will never need to modify or even look at this code.** The only exceptions are gltrace related functions, which are used in combination when a glgui-trace widget is setup and updated.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(make-gltrace w h mode vmin vmax vlo vhi)](make-gltrace) | Make a graphical data trace |
| [(gltrace-add t val)](gltrace-add) | Add a new data point to a trace |
| [_(gltrace-draw t x y w h)_](gltrace-draw) | **Deprecated** Draws a trace on a gui, use `glgui-draw` widget instead |
| [(gltrace-rescale t vmin vmax)](gltrace-rescale) | Update the scaling of a gltrace |
| [(gltrace-update t)](gltrace-update) | Update a trace |
| [(glOrtho left right bottom top near far)](glOrtho) | Transformation that produces a parallel projection |
| [(glColor4f r g b a)](glColor4f) | Sets a new floating point four-valued RGBA color |
| [(glTranslatef x y z)](glTranslatef) | Produces a translation by xyz |
| [(glScalef x y z)](glScalef) | Produces a nonuniform scaling along xyz axes |
| [(glRotatef a x y z)](glRotatef) | Produces a rotation of angle degrees around xyz |
| [(glVertexPointer size type stride pointer)](glVertexPointer) | Define an array of vertex data |
| [(glColorPointer size type stride pointer)](glColorPointer) |  Define an array of colors |
| [(glTexCoordPointer size type stride pointer)](glTexCoordPointer) | Define an array of texture coordinates |
| [(glGenTextures n textures)](glGenTextures) | Generates texture names |
| [(glDeleteTextures n textures)](glDeleteTextures) | Delete named textures |
| [(glTexImage2D target level internalFormat width height border format type data)](glTexImage2D) | Specify a two-dimensional texture image |
| [(glTexSubImage2D target level internalFormat width height border format type data)](glTexSubImage2D) | Specify a two-dimensional texture subimage |
| [(glLineWidth width)](glLineWidth) | Specify the width of rasterized lines |
| [(glDepthMask flag)](glDepthMask) | Enables writing into the depth buffer (for 3D use) |
| [(glCullFace mode)](glCullFace) | Determines which facets can be culled (for 3D use) |
| [(glFrustum left right bottom top nearVal farVal)](glFrustum) | Multiplies the current matrix by a perspective matrix (for 3D use) |
| [(glLoadIdentity)](glLoadIdentity) | Replace the current matrix with the identity matrix |
| [(glClear mask)](glClear) | Clear buffers to preset values  |
| [(glClearColor r g b a)](glClearColor) | Specify clear values for the color buffers |
| [(glMatrixMode mode)](glMatrixMode) | Specify which matrix is the current matrix |
| [(glPushMatrix)](glPushMatrix) | Push the current matrix stack |
| [(glPopMatrix)](glPopMatrix) | Pop the current matrix stack |
| [(glEnable cap)](glEnable) | Enable server-side GL capabilities |
| [(glDisable cap)](glDisable) | Disable server-side GL capabilities |
| [(glIsEnabled cap)](glIsEnabled) | Check if server-side GL capability is enabled |
| [(glGetError)](glGetError) | Get next available GL Error |
| [(glBlendFunc sfactor dfactor)](glBlendFunc) | Specify pixel arithmetic |
| [(glEnableClientState cap)](glEnableClientState) | Enable client-side capability |
| [(glDisableClientState cap)](glDisableClientState) | Disable client-side capability |
| [(glDrawArrays mode first count)](glDrawArrays) | Render primitives from array data |
| [(glBindTexture target texture)](glBindTexture) | Bind a named texture to a texturing target |
| [(glTexParameteri target pname param)](glTexParameteri) | Set texture parameters |
| [_(glCoreInit)_](glCoreInit) | OpenGL initialization. Happens automatically in [ln_glgui](Index-of-Module-ln_glgui) |
| [(glCoreColor c)](glCoreColor) | Set a texture color |
| [(glCore-registerhook h)](glCore-registerhook) | Registers a custom OpenGL hook to be rendered (for 3D use) |
| [(glCoreBegin type)](glCoreBegin) | Simulates an OpenGL `begin` call |
| [(glCoreEnd)](glCoreEnd) | Simulates an OpenGL `end` call |
| [(glCoreVertex2f x0 y0 . xtra)](glCoreVertex2f) | Simulate OpenGL `vertex` call |
| [(glCoreVertex3f x0 y0 z0 . xtra)](glCoreVertex3f) | Simulate OpenGL 3D `vertex` call |
| [(glCoreTextureCreate w h data . aux)](glCoreTextureCreate) | Creates a texture |
| [(glCoreTextureWidth t)](glCoreTextureWidth) | Returns the texture width |
| [(glCoreTextureHeight t)](glCoreTextureHeight) | Returns the texture height |
| [(glCoreTextureData t)](glCoreTextureData) | Returns texture data |
| [(glCoreClipPush . coords)](glCoreClipPush) | Manages a clip stack to crop textures |
| [(glCoreTextureDraw x y w0 h0 t x1 y1 x2 y2 r . colors)](glCoreTextureDraw) | Draws a rectangular texture with support for basic clipping |
| [(glCoreTexturePolygonDraw _cx _cy points t _r)](glCoreTexturePolygonDraw) | Draws a polygon shaped texture made of triangles |
| [(glCoreTextureUpdate t)](glCoreTextureUpdate) | Updates texture data (for dynamic textures) |
| [(_glCoreTextureBind t)](_glCoreTextureBind) | Bind a texture |
| [(_glCoreTextureInit t)](_glCoreTextureInit) | Initialize a texture |
| [(_glCoreTextureReset t)](_glCoreTextureReset) | Reset/clears a texture entry |
| [(glCoreTextureReset)](glCoreTextureReset) | Clear all textures |
