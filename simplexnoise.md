# [(simplexnoise real [real [real [real]]])](../blob/master/modules/simplexnoise/simplexnoise.scm)
Returns a perlin simplex noise value at the specified coordinate (1D, 2D, 3D or 4D).

|Parameter | Description |
|:--------:|-------------|
| real [real [real [real]]] | 1D, 2D, 3D or 4D coordinate |

### Example
Example 1: Return simplex noise values

```
(simplexnoise 0.25)      
.37936878204345703
(simplexnoise 0.25  123.)     
.3489357531070709
```
