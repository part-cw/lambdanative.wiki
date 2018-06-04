# Module: [ln_glgui](../blob/master/modules/ln_glgui)
The module ln_glgui provides a primitive GUI management system and all the regular widgets used in LambdaNative. This module is **REQUIRED** for any application with a GUI.

### Functions in this module:

| Function | Short Description |
|----------|-------------------|
| [(glgui-barchart g x y w h v c)](glgui-barchart) | Adds a barchart to the screen |
| [(glgui-battery g x y w h v)](glgui-battery) | Adds a battery icon to the screen |
| [(glgui-box g x y w h c)](glgui-box) | Plots a filled rectangle in color c |
| [(glgui-box-dragable g x y w h color cb)](glgui-box-dragable) | A special version of glgui-box that triggers a callback when dragged |
| [(glgui-dropdownbox g x y w h lst arrowcolor bgcolor bordercolor)](glgui-dropdownbox) | Dropdown box widget for choosing from a list of items |
| [(glgui-bubbleselector g x y w h images scale)](glgui-bubbleselector) | Creates a row of selectable images with a bubble effect |
| [(glgui-button-arrow g x y w h l img callback)](glgui-button-arrow) | Creates a clickable arrow button |
| [(glgui-button-arrow-string g x y w h l str fnt callback)](glgui-button-arrow-string) | Creates a clickable arrow button with a string label |
| [(glgui-button g x y w h img callback)](glgui-button) | Creates a button with an image texture. Supports toggle buttons with a list of images |
| [(glgui-button-string g x y w h str fnt callback . icon)](glgui-button-string) | Creates a button with a string label. Supports toggle buttons using a list of strings. |
| [(glgui-chat g x y w h dh lst fnt cb)](glgui-chat) |  Adds a chat dialog (list) to the screen |
| [(glgui-container g x y w h)](glgui-container) | Minimal container widget. Used to move or hide many grouped elements together. |
| [(glgui-framed-container g x y frame-w frame-h content-w content-h)](glgui-framed-container) | Container widget with a draggable interior. |
| [(glgui-datepicker g x y w h datemin datemax colorarrows colorhighlight colorvalue colorbg numfont monthfont)](glgui-datepicker) | Creates a date entry widget with YYYY MM DD value pickers |
| [(glgui-datepicker-unlimited g wgt)](glgui-datepicker) | Allows month and day pickers to go to every value, temporarily allowing values outside the set min and max (in month and day only) and invalid dates such as 2015 Feb 31. |
| [(glgui-datepicker-update-limits g wgt)](glgui-datepicker) | Reverses the effect of the above procedure, restricting available dates to be valid and within the set min and max. This will also change the currently selected value if it is no longer allowed. |
| [(glgui-datepicker-update-months strlist)](glgui-datepicker) | Updates the strings used for displaying months in all datepickers |
| [(glgui-datewheels g x y w h datemin datemax colorvalue colorshade numfont1 numfont2 monthfont1 monthfont2)](glgui-datewheels) | Creates a date entry widget with YYYY MM DD wheels |
| [(glgui-datewheels-unlimited g wgt)](glgui-datewheels) | Allows month and day wheels to go to every value, temporarily allowing values outside the set min and max (in month and day only) and invalid dates such as 2015 Feb 31. |
| [(glgui-datewheel-update-limits g wgt)](glgui-datewheels) | Reverses the effect of the above procedure, restricting available dates to be valid and within the set min and max. This will also change the currently selected value if it is no longer allowed. |
| [(glgui-datewheel-update-months strlist)](glgui-datewheels) | Updates the strings used for displaying months in all datepickers |
| [(glgui-propagate-set! p)](glgui-propagate-set!) | Controls whether events are sent to all widgets, or only the first one |
| [(glgui-resume)](glgui-resume) | Resume rendering of GUI elements after previous suspend |
| [(glgui-suspend)](glgui-suspend) | Suspend rendering of GUI elements, e.g. if moved to background |
| [(glgui-modal-set! v)](glgui-modal-set!) | Toggles display of modal widgets |
| [(glgui-orientation-set! o)](glgui-orientation-set!) | Set the default GUI orientation |
| [(glgui-width-get)](glgui-width-get) | Get GUI width |
| [(glgui-height-get)](glgui-height-get) | Get GUI height |
| [(glgui-horizontalvaluepicker g x y w h vmin vmax colorarrows colorhighlight colorvalue colorbg font . steps)](glgui-horizontalvaluepicker) | Creates a horizontally oriented number/text/icon picker widget. |
| [(glgui-event guis t x0 y0)](glgui-event) | Propagates an input event through all widgets of a given gui or guis |
| [(glgui-image g x y w h image color . bgcolor)](glgui-image) | Creates an image with given dimensions |
| [(glgui-keypad g x y w h fnt . keypad)](glgui-keypad) | A simple keypad/keyboard widget |
| [(glgui-native-keypad g x y w h . keypad)](glgui-native-keypad) | Support for OS native keyboard widget  - **requires `native-keypad`** MODULE inclusion |
| [(glgui-label g x y w h label fnt color . bgcolor)](glgui-label) | Create a label widget from a string |
| [(glgui-inputlabel g x y w h label fnt color . bgcolor)](glgui-inputlabel) | Create a label widget from a string, which takes focus on being clicked, thus makes it changeable |
| [(glgui-label-wrapped g x y w h label fnt color . bgcolor)](glgui-label-wrapped) | Create a wrapping label widget from a string |
| [(glgui-lineplot g x y w h xval yval color . axis)](glgui-lineplot) | Creates a line plot |
| [(glgui-list g x y w h dh lst cb . kcb)](glgui-list) | Creates a list containing elements composed of other widgets. |
| [(glgui-list-reset g wgt newlist)](glgui-list-reset) | Clears and resets a list widget for new content |
| [(make-glgui-lockpane x y w h splash fnt callback)](make-glgui-lockpane) | Creates a lockpane with a splash screen image |
| [(glgui-menubar g x y w h)](glgui-menubar) | Draws a shaded menubar |
| [(glgui-modal g img color)](glgui-modal) | Adds a simple modal widget |
| [(glgui-numberwheel g x y w h vmin vmax icon coloricon colorvalue colorshade font1 font2 icon2 . steps)](glgui-numberwheel) | Creates a horizontal oriented number/text wheel widget |
| [(glgui-pixmap g x y img . stretch)](glgui-pixmap) | Creates a pixmap image |
| [(glgui-plot g x y w h xval yval color lines? . axis)](glgui-plot) | Creates an XY plot |
| [(glgui-utf8-set! flag)](glgui-utf8-set!) | Changes UTF8 use for string<->glyphs conversion |
| [(glgui-recurrence g x y w h data color . bgcolor)](glgui-recurrence) | Create a recurrence plot |
| [(glgui-scatterplot g x y w h xval yval color . axis)](glgui-scatterplot) | Creates a scatterplot |
| [(string-split-width str w fnt)](string-split-width) | Returns a modified version of a string wrapped to fit into a specified width |
| [(string-split-width-break str w fnt)](string-split-width-break) | Returns a modified version of a string wrapped to fit into a specified width, will break in the middle of a word |
| [(string-split-width-rtl str w fnt)](string-split-width-rtl) | Returns a modified version of a right-to-left string wrapped to fit into a specified width |
| [(glgui-screenindicator g x y w h c)](glgui-screenindicator) | Create a screen indicator, mainly to indicate screen that can be navigated to using sliding motions |
| [(glgui-slider g x y w h vmin vmax icon coloricon colorvalue colorhandle bgcolor font1 font2 icon2 coloricon2 . steps)](glgui-slider) | Create a slider widget |
| [(glgui-sprite g . args)](glgui-sprite) | Create a sprite, with optional parameter arguments |
| [(glgui-timepicker g x y w h colorarrows colorhighlight colorvalue colorbg font)](glgui-timepicker) | Creates a time entry widget with HH and MM vertical value pickers. |
| [(glgui-timewheels-set-time g w hours minutes)](glgui-timewheels-set-time) | Sets the time displayed on the wheels using two strings |
| [(glgui-timewheels g x y w h colorvalue colorshade selfont unselfont)](glgui-timewheels) | Creates a time entry widget with HH and MM wheels |
| [(glgui-trace g x y w h trace color . lim)](glgui-trace) | Creates a widget that traces/draws waveform data |
| [(glgui-trace-slider g x y w h trace color popup-fnt . lim)](glgui-trace-slider) | Creates a widget that traces/draws waveform data and calls out values when pointed to |
| [(glgui-valuelabel g x y img fnt color)](glgui-valuelabel) | Creates a value/label indicator composed of a right aligned number and a left aligned label |
| [(glgui-verticalnumberwheel g x y w h vmin vmax icon coloricon colorvalue colorshade font1 font2 icon2 . steps)](glgui-verticalnumberwheel) | Creates a vertical oriented number/text wheel widget |
| [(glgui-verticalvaluelabel g x y img fnt color)](glgui-verticalvaluelabel) | Creates a value/label indicator composed of a right aligned number on top and a right aligned label below |
| [(glgui-verticalvaluepicker g x y w h vmin vmax colorarrows colorhighlight colorvalue colorbg font . steps)](glgui-verticalvaluepicker) | Creates a vertically oriented number/text/icon picker widget. |
| [(glgui-get g id . fb)](glgui-get) | Returns a state variable from a GUI context |
| [(glgui-set! g id val)](glgui-set!) | Sets a state variable in a GUI context |
| [(make-glgui . offset)](make-glgui) | Creates GUI object to add widgets |
| [(glgui-widget-add g . args)](glgui-widget-add) | Adds a widget to a GUI object |
| [(glgui-widget-clear! g w id)](glgui-widget-clear!) | Clears a parameter of a widget |
| [(glgui-widget-delete g w)](glgui-widget-delete) | Deletes a widget, used only temporarily, during application runtime |
| [(glgui-widget-get g w id)](glgui-widget-get) | Extracts parameters from a widget |
| [(glgui-widget-get-dyn g w id)](glgui-widget-get-dyn) | Extracts dynamic parameters, such as procedures, from a widget |
| [(glgui-widget-set! g w id val)](glgui-widget-set!) | Sets a parameter of a widget |
| [(glgui-widget-setglobal! g id val)](glgui-widget-setglobal!) | Sets a parameter for all widget in a given gui |