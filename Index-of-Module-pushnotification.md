# Module: [pushnotification](../blob/master/modules/pushnotification)
The PushNotification module allows sending and receiving of Apple Push Notification Service messages (and at a later time Google Cloud Messaging). 

| Function | Short Description |
|--------|-------------------|
| [(pushnotification-gettoken)](pushnotification-gettoken) | Retrieve the device token needed |
| [(pushnotification-apn-send certfile keyfile password token msg . badgenum)](pushnotification-apn-send) | Send an Apple Push Notification message |
| [(pushnotification-gcm-send apikey token msg . data)](pushnotification-gcm-send) | Send a Google Cloud Messaging message |
