# [(website-addhook table document proc)](../blob/master/modules/website/website.scm)

Installs a hook to serve a dynamic document.

| Parameter |  Description |
|:--------:|-------------|
|table|Website table|
|document|document name|
|proc|Procedure|


### Example
```
> (define db (website->table "example-website"))
> (website-addhook db "/content" (lambda (x)
    (string->u8vector (json-encode
       (table->list content)))))
> (website-serve db 8080)
```

