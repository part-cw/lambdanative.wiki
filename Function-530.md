# [(mqtt-setup . args)](../blob/master/modules/mqtt/mqtt.scm)
mqtt-setup initiates the connection to a MQTT broker.

|Parameter | Description |
|:--------:|-------------|
| _args_ | Optional: Subscription parameters |

| Attribute | Description |
|:---------:|-------------|
| clean-session 0)
| host | Hostname (Default: "127.0.0.1") |
| port | Port number (Default: 1883) |
| keepalive | (Default: 10) |
| timeout | (Default:  10) 
| max-packets | (Default:  100) 
| handler | (Default:  #f)
| subscriptions | (Default:  ())
| will | (Default:  #f) ;;  ("topic" "msg" qos retain)
| username | (Default:  #f)
| password | (Default:  #f)
| tls-version | (Default:  "tlsv1.2")
| tls-insecure | (Default:  #f)
| psk | (Default:  #f
| psk_identity | (Default:  #f)
| connected | (Default:  #f)
| id | (Default:  #f)
| mosq | (Default:  #f) 

### Example
Example 1: Make a connection to a mosquitto broker running on localhost:1883, subscribe to two topics, publish some data to them and wait for the results to show. Then unsubscribe from one topic and show that it's handler is no longer called. Finally close the connection properly.

    > (define store (make-store "test"))
    > (define m (mqtt-setup 'host "127.0.0.1" 'port 1883 
                            'handler (lambda (topic val) (for-each display (list topic ": " val "\n")))))
    > (thread-sleep! 0.5)
    > (mqtt-subscribe m "Test1" 2)
    #f
    > (mqtt-subscribe m "Test2" 2)
    #f
    > (mqtt-publish m "Test1" 123 2 0)
    #t
    > (mqtt-publish m "Test2" 123456 2 0)
    #t
    > (thread-sleep! 1.)
    Test1: 123
    Test2: 123456
    > (mqtt-unsubscribe m "Test1")
    #t
    > (mqtt-publish m "Test1" "blah" 2 0)
    #t
    > (mqtt-publish m "Test2" "LN1" 2 0)
    #t
    > (thread-sleep! 1.)
    Test2: LN1
    > (mqtt-disconnect m)
    0