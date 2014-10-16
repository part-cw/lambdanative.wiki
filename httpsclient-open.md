# [(httpsclient-open host . port)](../blob/master/modules/httpsclient/httpsclient.scm)
httpsclient-open establish a connection to an https server. 

|Parameter | Description |
|:--------:|-------------|
| host | hostname of the https server |
| _port_ | Optional: Port number to use for the connection. Default: 443 |

### Example
Example 1: Please see the [source](../blob/master/modules/httpsclient/httpsclient.scm) of [(httpsclient-test host src)](httpsclient-test) for an example.

Example 2: Get front page of www.google.com

    (define httpsclient:buf (##still-copy (make-u8vector 1024)))
    (if (fx= (httpsclient-open "www.google.com") 1) (begin
      (httpsclient-send (string->u8vector "GET / HTTP/1.0\r\nHost: www.google.com\r\n\r\n"))
      (if (fx> (httpsclient-recv httpsclient:buf) 0)
        (display (u8vector->string httpsclient:buf))(newline))
      (httpsclient-close)
    ))
