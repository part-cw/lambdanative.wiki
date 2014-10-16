# [(exception->string e)](../blob/master/modules/ln_core/log.scm)
exception->string converts an exception into readable string.

|Parameter | Description |
|:--------:|-------------|
| e | Exception to be converted |

### Example
Example 1: A safe call procedure from [rupi](../blob/master/modules/ln_core/log.scm).

    (define (rupi:safecall x . y)
      (with-exception-catcher
        (lambda (e) (rupi:log 1 "rupi:safecall : exception: " (exception->string e)) #f)
        (lambda () (apply x y))))
