# Module: [mqtt-store](../blob/master/modules/mqtt-store)
Module mqtt-store provides functions for sharing of [ln_store](../blob/master/modules/ln_store) data between processes using [mqtt](../blob/master/modules/mqtt). It allows seamless integration of distributed data stores, and can be used instead of [rupi](../blob/master/modules/rupi)

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(mqtt-store-setup store . x)](mqtt-store-setup) | Setup store sharing using a MQTT broker |
| [(mqtt-web store port)] (mqtt-web) | Create a simple MQTT inspector webserver |
