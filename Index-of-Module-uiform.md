# Module: [uiform](../blob/master/modules/uiform)
The uiform module provides a form-driven universal widget. Examples for its use can be found in the [LNhealth](../../LNhealth/blob/master/apps/LNhealth/main.scm) application. A description of the display elements available is found below the function descriptions.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(glgui-uiform g x y w h)](glgui-uiform) | Add a uiform widget to a gui |
| [(uiform-register name draw input)](uiform-register) | Register a new display element |
| [(uiform-register-legacy name draw input)](uiform-register-legacy) | Register a new display element using legacy syntax |
| [(dbclear id)](dbclear) | Clear a database table variable |
| [(dbget id . optdef)](dbget) | Retrieve a variable from the database table |
| [(dbset id val)](dbset) | Store a variable to the database table |
| [(dbload file key)](dbload) | Load database table from encrypted cdb file |
| [(dbsave file key db)](dbsave) | Save database table to encrypted cdb file |
| [(sa-database->file t file)](sa-database->file) | |
| [(sa-file->database file)](sa-file->database) | | 
| [(sane id saneproc missingmsg invalidmsg)](sane) | |
| [(stclear id)](stclear) | |
| [(stget id . optdef)](stget) | |
| [(stgetnclear id . optdef)](stgetnclear) | |
| [(stset id val)](stset) | |
| [(uiform-db-listinsert! id element)](uiform-db-listinsert!) | |
| [(uiform-db-listremove! id element)](uiform-db-listremove!) | |
| [(uiclear id)](uiclear) | Clear a dynamic parameter in the uiform widget |
| [(uiget id . optdef)](uiget) | Gets a dynamic parameter from the uiform widget |
| [(uiset id val)](uiset) | Sets a dynamic parameter in the uiform widget |
| [(xxclear location . args)](xxclear) | |
| [(xxget location . args)](xxget) | |
| [(xxset location . args)](xxset) | |
| [(uiform-timer-reset)](uiform-timer)| Resets the uiform timer widget |
| [(uiform-timer-start)](uiform-timer) | Starts the counter on the uiform timer widget |

### GUI elements in this module

| Name | Short Description |
|--------|-------------------|
| [(spacer . args)](uiform-spacer) | Empty space |
| [(image . args)](uiform-image) | Image |
| [(label . args)](uiform-label) | Label |
| [(textentry . args)](uiform-textentry) | Text entry box (and keypad) |
| [(multilinetextentry . args)](uiform-multilinetextentry) | Multi line text entry box (and keypad) |
| [(dateentry . args)](uiform-dateentry) | Date entry box (and keypad) |
| [(timeentry . args)](uiform-timeentry) | Time entry box (and keypad) |
| [(button . args)](uiform-button) | Button |
| [(progress . args)](uiform-progress) | Progress bar |
| [(dmencode . args)](uiform-dmencode) | Encode a data matrix |
| [(dmdecode . args)](uiform-dmdecode) | Decode a picture of a data matrix |
| [(camera . args)](uiform-camera) | Space to take and display a photo |`
| [(video . args)](uiform-video) | Space to take and display a video |
| [(radiobox . args)](uiform-radiobox) | Single radiobox toggle |
| [(checkbox . args)](uiform-checkbox) | Single checkbox |
| [(dropdown . args)](uiform-dropdown) | Dropdown menu |
| [(list . args)](uiform-list) | List of strings |
| [(checklist . args)](uiform-checklist) | List of checkboxes |
| [(graph . args)](uiform-graph) | Line trace of data |
| [(slider . args)](uiform-slider) | Slider to choose a numerical value from a range |
| [(timer . args)](uiform-timer) | A timer (countdown or expired time) |