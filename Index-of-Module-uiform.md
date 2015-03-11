# Module: [uiform](../blob/master/modules/uiform)
The uiform module provides a form-driven universal widget. Examples for its use can be found in the [LNhealth](../../LNhealth/blob/master/apps/LNhealth/main.scm) application. A description of the display elements available is found below the function descriptions.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(dbclear id)](dbclear) | |
| [(dbget id . optdef)](dbget) | |
| [(dbload file key)](dbload) | |
| [(dbsave file key db)](dbsave) | |
| [(dbset id val)](dbset) | |
| [(glgui-uiform g x y w h)](glgui-uiform) | Add a uiform widget to a gui |
| [(sa-database->file t file)](sa-database->file) | |
| [(sa-file->database file)](sa-file->database) | | 
| [(sane id saneproc missingmsg invalidmsg)](sane) | |
| [(stclear id)](stclear) | |
| [(stget id . optdef)](stget) | |
| [(stgetnclear id . optdef)](stgetnclear) | |
| [(stset id val)](stset) | |
| [(uiclear id)](uiclear) | |
| [(uiform-db-listinsert! id element)](uiform-db-listinsert!) | |
| [(uiform-db-listremove! id element)](uiform-db-listremove!) | |
| [(uiget id . optdef)](uiget) | |
| [(uiset id val)](uiset) | |
| [(xxclear location . args)](xxclear) | |
| [(xxget location . args)](xxget) | |
| [(xxset location . args)](xxset) | |

### GUI elements in this module

| Name | Short Description |
|--------|-------------------|
| [spacer](uiform-spacer) | Empty space |
| [image](uiform-image) | Image |
| [label](uiform-label) | Label |
| [textentry](uiform-textentry) | Text entry box (and keypad) |
| [timeentry](uiform-timeentry) | Time entry box (and keypad) |
| [button](uiform-button) | Button |
| [progress](uiform-progress) | Progress bar |
| [dmencode](uiform-dmencode) | Encode a data matrix |
| [dmdecode](uiform-dmdecode) | Decode a picture of a data matrix |
| [camera](uiform-camera) | Space to take and display a photo |
| [radiobox](uiform-radiobox) | Single radiobox |
| [checkbox](uiform-checkbox) | Single checkbox |
| [dropdown](uiform-dropdown) | Dropdown menu |
| [list](uiform-list) | List of strings |
| [checklist](uiform-checklist) | List of checkboxes |
| [graph](uiform-graph) | Line trace of data |
