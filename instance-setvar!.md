# [(instance-setvar! store instance name val)](../blob/master/modules/scheduler/instance.scm)
instance-setvar! set an internal variable in a plugin instance.

|Parameter | Description |
|:--------:|-------------|
| store | Data store name |
| instance | Plugin instance name |
| name | Variable name to be set |
| val | Value, variable name is set to |

### Example
Example 1: Internal function from [dse](../blob/master/plugins/dse/dse.scm) plugin, where two internal variables "FactList" and "RepeatFactList" are cleared upon case start.

    (define (dse:caseinit store instance)
      (instance-setvar! store instance "FactList" '())
      (instance-setvar! store instance "RepeatFactList" '())
    )
