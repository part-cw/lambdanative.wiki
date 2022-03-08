# Module: [redcap](../blob/master/modules/redcap)
The REDCap module allows data import and export to a Research Electronic Data Capture server. The project's website is [http://www.project-redcap.org/](http://www.project-redcap.org/).

| Function | Short Description |
|--------|-------------------|
| [(redcap-url-set! url)](redcap-url-set!) | Set the REDCap URL if server uses non-standard url |
| [(redcap-port-set! port)](redcap-port-set!) | Set the REDCap port if server uses non-standard port |
| [(redcap-export-metadata host token . xargs)](redcap-export-metadata) | Export the REDCap data dictionary |
| [(redcap-export-instrument host token . xargs)](redcap-export-instrument) | Export all instruments for a REDCap project |
| [(redcap-export-report host token report . xargs)](redcap-export-report) | Export a data report from a REDCap project |
| [(redcap-import-record host token record data . xargs)](redcap-import-record) | Import record into REDCap using lists of data |
| [(redcap-import-record-csv host token str . xargs)](redcap-import-record-csv) | Import record into REDCap using csv strings |
| [(redcap-export-records host token . xargs)](redcap-export-records) | Export records from REDCap |
| [(redcap-export-project-info host token . xargs)](redcap-export-project) | Export project from REDCap |
| [(redcap-get-next-instance host token record form)](redcap-get-next-instance) | Get the next instance index guaranteed to be available |
| [(redcap-export-ids host token . xargs)](redcap-export-ids) | Export all primary ids for a REDCap project |
| [(redcap-delete-records host token records)](redcap-delete-records) | Delete records from a REDCap project |
| [(redcap-export-fieldnames host token)](redcap-export-fieldnames) | Exports all filenames for a REDCap project |
| [(redcap-import-file host token record field filename . xargs)](redcap-import-file) | Upload a file to a REDCap project |
| [(redcap-export-file host token record field . xargs)](redcap-export-file) | Exports a file from a REDCap project |
| [(redcap-delete-file host token record field . xargs)](redcap-delete-file) | Delete a file from a REDCap project |