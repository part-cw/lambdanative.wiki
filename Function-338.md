# [(glgui-get g id . fb)](../blob/master/modules/ln_glgui/widget.scm)

This function is used to return state parameter store in a GUI context.

|Parameter | Description |
|--------|-------------|
| g | GUI context handle |
| id | parameter symbol identifier |
| fb | Optional fallback parameter to be returned if undefined |

### Example

```
> (glgui-get mygui 'myguistate 'undefined)
'undefined
> (glgui-set! mygui 'myguistate 12)
> (glgui-get mygui 'myguistate 'undefined)
12
```
