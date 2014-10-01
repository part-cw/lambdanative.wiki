# Module: [pregexp](../blob/master/modules/pregexp)

The `pregexp` module contains Dorai Sitaram's portable library for regular expressions. Please refer to [http://www.ccs.neu.edu/home/dorai/pregexp/](http://www.ccs.neu.edu/home/dorai/pregexp/) for instructions on use. The functions in the module are listed below with relative links into the pregexp API documention:

| Function |
|--------|
| [pregexp](http://www.ccs.neu.edu/home/dorai/pregexp/index-Z-H-2.html#node_sec_2.1) |
| [pregexp‑match‑positions](http://www.ccs.neu.edu/home/dorai/pregexp/index-Z-H-2.html#node_sec_2.2) |
| [pregexp‑match](http://www.ccs.neu.edu/home/dorai/pregexp/index-Z-H-2.html#node_sec_2.3) |
| [pregexp‑split](http://www.ccs.neu.edu/home/dorai/pregexp/index-Z-H-2.html#node_sec_2.4) |
| [pregexp‑replace](http://www.ccs.neu.edu/home/dorai/pregexp/index-Z-H-2.html#node_sec_2.5) |
| [pregexp‑replace*](http://www.ccs.neu.edu/home/dorai/pregexp/index-Z-H-2.html#node_sec_2.6) |
| [pregexp‑quote](http://www.ccs.neu.edu/home/dorai/pregexp/index-Z-H-2.html#node_sec_2.7) |

### Examples
Example froms [modules/sanestring/sanestring.scm](../blob/master/modules/sanestring/sanestring.scm) to check a date following the ISO format

    (define (sanestring-dob s)
      (let* ((yyyy "(?x: 19[1-9][0-9] | 20[0-9][0-9] )")
             (mm "(?x: 0[0-9] | 1[0-2] )")
             (dd "(?x: [0-2][0-9] | 3[0-1] )")
             (dob (string-append "^" yyyy "\\-" mm "\\-" dd "$")))
        (pregexp-match dob s)
      ))
