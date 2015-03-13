# [(uiclear id)](../blob/master/modules/uiform/uiform.scm)
uiclear clears a dynamic parameter in the uiform widget. It is a wrapper around [(glgui-widget-clear! g w id)](glgui-widget-clear!).

|Parameter | Description |
|:--------:|-------------|
| id | Parameter name to be cleared |

### Example
Example 1: Clear the sxzsrc parameter in uiform widget

    (uiclear 'sxzsrc)