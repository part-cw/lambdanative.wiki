# [(uiget id . optdef)](../blob/master/modules/uiform/uiform.scm)
uiget extracts a dynamic parameter from the uiform widget. It is a wrapper around [(glgui-widget-get-dyn g w id)](glgui-widget-get-dyn).

|Parameter | Description |
|:--------:|-------------|
| id | The Graphical User Interface (GUI) this widget belongs to |
| _optdef_ | Optional: Default value if not set in widget |

### Example
Example 1: Get parameter sxzsrc from widget

    (uiget 'sxzsrc #f)