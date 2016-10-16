# Module: [localnotification](../blob/master/modules/localnotification)
The LocalNotification module allows setup and receipt of local notifications on mobile devices (currently only android and ios). 

| Function | Short Description |
|--------|-------------------|
| [(localnotification-schedule str time . repeataftermin)](localnotification-schedule) | Schedule one new local notification |
| [(localnotification-schedule-batch nfs0)](localnotification-schedule-batch) | Schedule a list of new local notifications |
| [(localnotification-cancel id)](localnotification-cancel) | Cancel one local notification |
| [(localnotification-cancel-batch ids)](localnotification-cancel-batch)| Cancel a list of local notifications |
| [(localnotification-cancelall)](localnotification-cancelall) | Cancel all scheduled local notifications | 
| [(localnotification-getalert)](localnotification-getalert) | Retrieve the text of the last local notification that fired |