# Module: [ln_glgui](../blob/master/modules/ln_glgui)
The module ln_glgui provides a primitive GUI management system and all the regular widgets used in LambdaNative. This module is **REQUIRED** for any application with a GUI.

### Functions in this module:

| Function | Short Description |
|----------|-------------------|
| [(glgui-battery g x y w h v)](Function-289) | Adds a battery icon to the screen |
| [(glgui-box g x y w h c)](Function-292) | Plots a filled rectangle in color c |
| [(glgui-box-dragable g x y w h color cb)](Function-293) | A special version of glgui-box that triggers a callback when dragged |
| [(glgui-dropdown-box g x y w h lst fnt color bgcolor)](Function-448) | Dropdown box widget for choosing from a list of items |
| [(glgui-button-arrow g x y w h l img callback)](Function-294) | Creates a clickable arrow button |
| [(glgui-button-arrow-string g x y w h l str fnt callback)](Function-295) | Creates a clickable arrow button with a string label |
| [(glgui-button g x y w h img callback)](Function-296) | Creates a button with an image texture. Supports toggle buttons with a list of images |
| [(glgui-button-string g x y w h str fnt callback . icon)](Function-297) | Creates a button with a string label. Supports toggle buttons using a list of strings. |
| [(glgui-chat g x y w h dh lst fnt cb)](Function-299) |  Adds a chat dialog (list) to the screen |
| [(glgui-container g x y w h)](Function-300) | Minimal container widget. Used to move or hide many grouped elements together. |
| [(glgui-datepicker g x y w h datemin datemax colorarrows colorhighlight colorvalue colorbg numfont monthfont)](glgui-datepicker) | Creates a date entry widget with YYYY MM DD value pickers |
| [(glgui-datewheels g x y w h datemin datemax colorvalue colorshade numfont1 numfont2 monthfont1 monthfont2)](Function-301) | Creates a date entry widget with YYYY MM DD wheels |
| [(glgui-propagate-set! p)](Function-302) | Controls whether events are sent to all widgets, or only the first one keeping it |
| [(glgui-resume)](Function-303) | Resume rendering of GUI elements after previous suspend |
| [(glgui-suspend)](Function-465) | Suspend rendering of GUI elements, e.g. if moved to background |
| [(glgui-modal-set! v)](Function-304) | Toggles display of modal widgets |
| [(glgui-orientation-set! o)](Function-305) | Set the default GUI orientation |
| [(glgui-width-get)](Function-306) | Get GUI width |
| [(glgui-height-get)](Function-307) | Get GUI height |
| [(glgui-event guis t x0 y0)](Function-311) | Propagates an input event through all widgets of a given gui or guis |
| [(glgui-image g x y w h image color . bgcolor)](Function-312) | Creates an image with given dimensions |
| [(glgui-keypad g x y w h fnt . keypad)](Function-314) | A simple keypad/keyboard widget |
| [(glgui-label g x y w h label fnt color . bgcolor)](Function-315) | Create a label widget from a string |
| [(glgui-inputlabel g x y w h label fnt color . bgcolor)](Function-317) | Create a label widget from a string, which takes focus on being clicked, thus makes it changeable |
| [(glgui-label-wrapped g x y w h label fnt color . bgcolor)](Function-318) | Create a wrapping label widget from a string |
| [(glgui-list g x y w h dh lst cb . kcb)](Function-319) | Creates a list containing elements composed of other widgets. |
| [(glgui-list-reset g wgt newlist)](Function-320) | Clears and resets a list widget for new content |
| [(make-glgui-lockpane x y w h splash fnt callback)](Function-321) | Creates a lockpane with a splash screen image |
| [(glgui-menubar g x y w h)](Function-322) | Draws a shaded menubar |
| [(glgui-modal g img color)](Function-323) | Adds a simple modal widget |
| [(glgui-numberwheel g x y w h vmin vmax icon coloricon colorvalue colorshade font1 font2 icon2 . steps)](Function-324) | Creates a horizontal oriented number/text wheel widget |
| [(glgui-pixmap g x y img . stretch)](Function-325) | Creates a pixmap image |
| [(glgui-utf8-set! flag)](Function-174) | Changes UTF8 use for string<->glyphs conversion |
| [(string-split-width str w fnt)](Function-327) | Returns a modified version of a string wrapped to fit into a specified width |
| [(string-split-width-rtl str w fnt)](Function-172) | Returns a modified version of a right-to-left string wrapped to fit into a specified width |
| [(glgui-screenindicator g x y w h c)](Function-328) | Create a screen indicator, mainly to indicate screen that can be navigated to using sliding motions |
| [(glgui-slider g x y w h vmin vmax icon coloricon colorvalue colorhandle bgcolor font1 font2 icon2 coloricon2 . steps)](Function-329) | Create a slider widget |
| [(glgui-sprite g . args)](Function-330) | Create a sprite, with optional parameter arguments |
| [(glgui-timepicker g x y w h colorarrows colorhighlight colorvalue colorbg font)](glgui-datepicker) | Creates a time entry widget with HH and MM vertical value pickers. |
| [(glgui-timewheels-set-time g w hours minutes)](Function-331) | Sets the time displayed on the wheels using two strings |
| [(glgui-timewheels g x y w h colorvalue colorshade selfont unselfont)](Function-332) | Creates a time entry widget with HH and MM wheels |
| [(glgui-trace g x y w h trace color . lim)](Function-333) | Creates a widget that traces/draws waveform data |
| [(glgui-trace-slider g x y w h trace color popup-fnt . lim)](Function-334) | Creates a widget that traces/draws waveform data and calls out values when pointed to |
| [(glgui-valuelabel g x y img fnt color)](Function-335) | Creates a value/label indicator composed of a right aligned number and a left aligned label |
| [(glgui-verticalnumberwheel g x y w h vmin vmax icon coloricon colorvalue colorshade font1 font2 icon2 . steps)](Function-336) | Creates a vertical oriented number/text wheel widget |
| [(glgui-verticalvaluelabel g x y img fnt color)](Function-337) | Creates a value/label indicator composed of a right aligned number on top and a right aligned label below |
| [(glgui-verticalvaluepicker g x y w h vmin vmax colorarrows colorhighlight colorvalue colorbg font . steps)](glgui-verticalvaluepicker) | Creates a vertically oriented number/text/icon picker widget. |
| [(glgui-get g id . fb)](Function-338) | Returns a state variable from a GUI context |
| [(glgui-set! g id val)](Function-339) | Sets a state variable in a GUI context |
| [(make-glgui . offset)](Function-340) | Creates GUI object to add widgets |
| [(glgui-widget-add g . args)](Function-341) | Adds a widget to a GUI object |
| [(glgui-widget-delete g w)](Function-342) | Deletes a widget, used only temporarily, during application runtime |
| [(glgui-widget-get g w id)](Function-343) | Extracts parameters from a widget |
| [(glgui-widget-get-dyn g w id)](Function-344) | Extracts dynamic parameters, such as procedures, from a widget |
| [(glgui-widget-set! g w id val)](Function-345) | Sets a parameter of a widget |
| [(glgui-widget-setglobal! g id val)](Function-346) | Sets a parameter for all widget in a given gui |
