# [(function-exists? func)](../blob/master/modules/ln_core/misc.scm)
function-exists? tests if a function named func exists.

|Parameter | Description |
|:--------:|-------------|
| func | String or symbol to test for existence |

### Example
Example 1: Check if a function "s5-init", which is declared in a different module, exists to add a new monitor driver to an existing list of supported drivers.

    (if (function-exists? "s5-init") 
      (eval '(monitor-add-driver (list "S/5" s5-init s5-run s5-close))))


