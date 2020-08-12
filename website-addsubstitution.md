# [(website-addsubstitution token proc)](../blob/master/modules/website/website.scm)

Register a content substitution hook to serve a dynamic document.

| Parameter |  Description |
|:--------:|-------------|
|token|String to be replaced|
|proc|String or procedure to replace token with|


### Example
```
(website-addhook #f "/index.html"
  (lambda (args)
    (let ((data (cadr (assoc "DATA" args))))
      (website-substitute data))))
      data)))

(website-addhook #f "/index.html" "<h1>[TEXT]</h1>[PROC]")

(website-addsubstitution "[TEXT]" "replaced text")
(website-addsubstitution "[PROC]" (let ((a 0)) (lambda () (set! a (+ a 1)) (number->string a))))

(website-serve #f 8080)
```
