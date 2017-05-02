# [(redcap-import-file host token record field filename . xargs)](../blob/master/modules/redcap/redcap.scm)
redcap-import-file uploads a file to a REDCap project

|Parameter | Description |
|:--------:|-------------|
| host | Server hostname |
| token | Authentication token (project and user specific!) |
| record | Primary id of record |
| field | Field variable name for which the file is uploaded |
| filename | Filename of the file being uploaded. Include full path if needed. |
| _xargs_ | Optional: Additional parameters, such as 'event, 'repeat, or 'form can be specified here |

### Example
Example 1: Importing a file to a project.

    > ;;Testing Import File function
    > (define redcap:token "54CC....CC10")
    > (define redcap:hostname "redcap.INSTITUTIONNAME.ca")
    > (redcap-import-file redcap:hostname redcap:token "1" "file2" "data.csv" 'event "test_event_arm_1")
    #f
