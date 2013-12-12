# [(glgui-datewheels g x y w h datemin datemax colorvalue colorshade bignumfont smlnumfont2 bigmonthfont smlmonthfont)](../blob/master/modules/ln_glgui/datewheels.scm)
glgui-datewheels creates a date entry widget consisting of three vertical wheels for month, date (of month), and year. Using this widget, a user can enter a date between the datemin and datemax.

|Parameter | Description |
|:--------:|-------------|
| g | Graphical User Interface (GUI) for this widget |
| x | Lower left corner along the x-axis in pixels |
| y | Lower left corner along the y-axis in pixels |
| w | Width of the element in pixels |
| h | Height of the element in pixels |
| datemin | The minimum (earliest) date (in seconds) allowed to be chosen in the widget. If false, Jan 1st 1970 is used |
| datemax | The maximum (latest) date (in seconds) allowed to be chosen in the widget. If false, then the end of the next year is used. |
| colorvalue | Color of the selected value in the wheel |
| colorshade | Wheel background color shade |
| bignumfont | Font for the larger selected date and year value |
| smlnumfont | Font for the smaller unselected date and year value |
| bigmonthfont | Font for the larger selected month value |
| smlmonthfont | Font for the smaller unselected month value |

### Example
Example 1: Creates datewheels at coordinates 20,20, width 260, height 160 with the date range limited between 1950 and 2015. The same font (arial_20) is used for all text, which is a black number on a gray wheel.

    (set! dw (glgui-datewheels gui 20 20 260 (* 5 32)                         
               (string->seconds "1950/01/01 00:00" "%Y/%m/%d %H:%M")
               (string->seconds "2015/12/31 00:00" "%Y/%m/%d %H:%M")
               Black (color-shade White 0.5) arial_20.fnt arial_20.fnt arial_20.fnt 
               arial_20.fnt))

### Attributes

Besides the parameters set in the above procedure, the widget has the following attributes that can be set using glgui-widget-set! and retrieved using glgui-widget-get:

|Attribute | Default Value | Description |
|:--------:|:-------:|-------------|
| callback | False | If a procedure, this procedure is called when any of the wheels is changed to a new value, with the following two parameters: the Graphical User Interface and the widget. |
| defaultvalue | Today's Date | This is initially set the same as the value. This is not used internally by the widget, but can be used to store a default date. |
| displayorder | GUI_YEAR_MONTH_DAY | The order of the date wheels. This can also be set to GUI_DAY_MONTH_YEAR or GUI_MONTH_DAY_YEAR. |
| hidden | False | If true, the widget is not displayed. |
| topdown | True | By default, the larger numbers (latest dates) of the date wheels are displayed at the bottom of the wheels. By setting this to true, the values are reversed, with the larger numbers at the top. |
| value | Today's Date | The current date to show on the wheels (in seconds). This defaults to today's date unless that is out of the range given, and then it uses the datemin or datemax, which ever is closest to today's date. |

### Example
Example 2: Retrieves the current date value of the datewheels created in Example 1. This is a Unix timestamp (number of seconds since January 1st, 1970).

    (glgui-widget-get gui dw 'value)