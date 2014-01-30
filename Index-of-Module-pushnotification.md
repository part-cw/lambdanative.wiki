# Module: [pushnotification](../blob/master/modules/pushnotification)
The PushNotification module allows sending and receiving of Apple Push Notification Service messages (and at a later time Google Cloud Messaging). This module also requires [httpsclient] to be included in the application's MODULES file. 

| Function | Short Description |
|--------|-------------------|
| [(pushnotification-gettoken)](Function-527) | Retrieve the device token needed |
| [(pushnotification-send certfile keyfile password token msg . badgenum)](Function-528) | Send a push notification message |