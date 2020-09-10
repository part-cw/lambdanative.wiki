# [(redcap-export-project host token . xargs)](../blob/master/modules/redcap/redcap.scm)
`redcap-export-project` exports project info from REDCap.

| Parameter | Description |
|:---------:|-------------|
| host | Server hostname |
| token | Authentication token (project and user specific!) |
| _xargs_ | Optional parameters; see below |

Optional parameters must come in pairs of `'symbol "string"` or `'symbol '("list" "of" "strings")`.

| Optional Parameter | Description |
|:------------------:|-------------|
| 'format" | Declares the format of the returned data. defaults to "json" |

Returns #f if something fails

