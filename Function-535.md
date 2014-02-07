# [(mqtt-store-setup store . x)](../blob/master/modules/mqtt-store/mqtt-store.scm)
mqtt-store-setup sets up [ln_store](../blob/master/modules/ln_store) sharing using a MQTT broker.

|Parameter | Description |
|:--------:|-------------|
| store | Store name |
| _args_ | Optional: MQTT arguments |

*Note*: All arguments natively supported by [(mqtt-setup . args)](./Function-530) are also supported here. Only new arguments are listed below

| Attribute | Description |
|:---------:|-------------|
| subscribe | List of ("variable" "mqtt-topic" qos) lists, which are imported | 
| publish | List of ("variable" "mqtt-topic" qos ) lists, which are exported | 