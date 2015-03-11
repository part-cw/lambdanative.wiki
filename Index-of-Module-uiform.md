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
| [spacer](uiform:spacer) | |
| [image](uiform:image) | |
| [label](uiform:label) | |
| [textentry](uiform:textentry) | |
| [timeentry](uiform:timeentry) | |
| [button](uiform:button) | |
| [progress](uiform:progress) | |
| [dmencode](uiform:dmencode) | |
| [dmdecode](uiform:dmdecode) | |
| [camera](uiform:camera) | |
| [radiobox](uiform:radiobox) | |
| [checkbox](uiform:checkbox) | |
| [dropdown](uiform:dropdown) | |
| [list](uiform:list) | |
| [checklist](uiform:checklist) | |
| [graph](uiform:graph) | |