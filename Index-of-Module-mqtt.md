# Module: [mqtt](../blob/master/modules/mqtt)
Module mqtt provides functions for the machine-to-machine (M2M)/"Internet of Things" connectivity protocol. MQ Telemetry Transport ([MQTT](http://mqtt.org/)) uses a publish-subscribe messaging pattern, which requires a message broker to enable the communication between MQTT clients. The broker is responsible for distributing messages to interested clients based on the topic of a message. 

This implementation adds automated reconnection in the event of a disconnect, and automatic resubscription to subscribed topics.

**Note**: This requires [libcrypto](https://www.openssl.org/), [libssl](https://www.openssl.org/), and [libmosquitto](http://mosquitto.org/) to be included in the applications `LIBRARIES` file.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(make-mqtt . args)](Function-535) | Create and return an MQTT instance |
| [(mqtt-reset t . args)](Function-530) | Reset an MQTT instance |
| [(mqtt-subscribe t topic qos)](Function-531) | Subscribe to an MQTT topic |
| [(mqtt-unsubscribe t topic)](Function-532) | Unsubscribe from an MQTT topic |
| [(mqtt-publish t topic msg qos retain)](Function-533) | Publish an MQTT topic |
| [(mqtt-destroy t)](Function-534) | Destroy an MQTT instance |