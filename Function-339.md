# [(glgui-set! g id val)](../blob/master/modules/ln_glgui/widget.scm)

This function can be used to store GUI related state in a GUI context.

|Parameter | Description |
|:--------:|-------------|
| g | gui handle |
| id | parameter symbol |
| val | parameter value |

### Example

```
> (glgui-get mygui 'myguistate 'undefined)
'undefined
> (glgui-set! mygui 'myguistate 12)
> (glgui-get mygui 'myguistate 'undefined)
12
```
