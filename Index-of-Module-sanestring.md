# Module: [sanestring](../blob/master/modules/sanestring)
The sanestring module contains procedures for testing that strings meet specific patterns. These procedures make use of the [pregexp](Index-of-Module-pregexp) module. All procedures return false when the conditions are not met and return a one item list with the string s when then conditions are met.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| (sanestring-alpha s) | Checks if the string contains only letters |
| (sanestring-alphanum s) | Checks if the string contains only letter and numbers |
| (sanestring-capostal s) | Checks if the string is a valid Canadian postal code |
| (sanestring-dob s) | Checks if the string is a valid date in the format YYYY-MM-DD |
| (sanestring-email s) | Checks if the string is a valid email |
| (sanestring-height-cm s) | Checks if the string is a valid height in cm (integer between "30"-"229") |
| (sanestring-hh s) | Checks if the string is a two digit integer between "00"-"23" |
| (sanestring-hh:mm s) | Checks if the string is a valid time of day |
| (sanestring-hours s) | Checks if the string is an integer between "0"-"23" |
| (sanestring-ipaddr s) | Checks if the string is a valid IP address |
| (sanestring-mm s) | Checks if the string is a two digit integer between "00"-"59" |
| (sanestring-naphone s) | Checks if the string is a valid North American phone number |
| (sanestring-nonempty s) | Checks if the string is not empty |
| (sanestring-num s) | Checks if the string contains only the digits "0"-"9" |
| (sanestring-months s) | Checks if the string is a valid month number "0-12" |
| [(sanestring-small-hours-decimal s)](sanestring-small-hours-decimal) | Checks if the strings is a float between "0.0"-"19.9" |
| (sanestring-weight-kg s) | Checks if the string is a valid weight in kg (float between "2.0"-"199.9") |


