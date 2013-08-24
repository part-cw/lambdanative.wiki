# Module: [redcap](../blob/master/modules/redcap)
The REDCap module allows data export-/import to an Research Electronic Data Capture server. The project's website is [http://www.project-redcap.org/](http://www.project-redcap.org/).

| Function | Short Description |
|--------|-------------------|
| [(redcap-url-set! url)](Function-178) | Set the REDCap URL if server uses non-standard url |
| [(redcap-export-metadata host token . xargs)](Function-384) | Export the REDCap data dictionary |
| [(redcap-import-record host token record data . xargs)](Function-385) | Import Record into REDCap using lists of data |
| [(redcap-import-record-csv host token str . xargs)](Function-386) | Import Record into REDCap using csv strings |
| [(redcap-export-records host token . xargs)](Function-387) | Export Records from REDCap |
| [(redcap-export-ids host token . xargs)](Function-388) | Export all primary ids for a given project from REDCap |
| [(redcap-import-file host token record field filename . xargs)](Function-389) | Upload a file to a REDCap project |
| [(redcap-export-file host token record field . xargs)](Function-390) | Exports a file from a REDCap project |