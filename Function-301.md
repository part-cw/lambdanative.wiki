# [(glgui-datewheels g x y w h datemin datemax colorvalue colorshade numfont1 numfont2 monthfont1 monthfont2)](../blob/master/modules/ln_glgui/datewheels.scm)
glgui-datewheels creates a date entry widget consisting of three vertical wheels for month, date (of month), and year. 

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
| numfont1 | Font for the larger selected date and year value |
| numfont2 | Font for the smaller unselected date and year value |
| monthfont1 | Font for the larger selected month value |
| monthfont2 | Font for the smaller unselected month value |

### Example
Example 1: Create a datewheel at coordinates 20,20, width 260, height 160 with the date range limited between 1950 and 2015. The same font (arial_20) is used for all text, which is a black number on a gray wheel.

    (set! dw (glgui-datewheels gui 20 20 260 (* 5 32)                         
               (string->seconds "1950/01/01 00:00" "%Y/%m/%d %H:%M")
               (string->seconds "2015/12/31 00:00" "%Y/%m/%d %H:%M")
               Black (color-shade White 0.5) arial_20.fnt arial_20.fnt arial_20.fnt 
               arial_20.fnt))