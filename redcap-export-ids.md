# [(redcap-export-ids host token . xargs)](../blob/master/modules/redcap/redcap.scm)
`redcap-export-ids` exports all primary ids for a given project from REDCap.

| Parameter | Description |
|:---------:|-------------|
| host | Server hostname |
| token | Authentication token (project and user specific!) |
| _xargs_ | Optional parameters; see below |

Optional parameters must come in pairs of `'symbol "string"`.

| Optional Parameter | Description |
|:------------------:|-------------|
| 'event "[event]" | Gets primary ids of given event in longitudinal projects. |

### Example
Example 1: Exporting all primary ids of a project.

    > ;;Testing Export Ids function
    > (define redcap:token "54CC....CC10")
    > (define redcap:hostname "redcap.INSTITUTIONNAME.ca")
    > (redcap-export-ids redcap:hostname redcap:token)
    ("1" "2" "4" "4")
