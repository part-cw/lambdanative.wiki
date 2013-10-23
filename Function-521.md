# [(glFrustum left right bottom top nearVal farVal)](../blob/master/modules/ln_glcore/glcore-ffi.scm)
glFrustum multiplies the current matrix by a perspective matrix.

|Parameter | Description |
|:--------:|-------------|
| left | Coordinates for left vertical clipping plane |
| right | Coordinates for right vertical clipping plane |
| bottom | Coordinate for bottom horizontal clipping plane |
| top | Coordinate for top horizontal clipping plane |
| nearVal | Distances to near depth clipping planes. _>0_ |
| farVal | Distances to far depth clipping planes. _>0_ |

### Example
Example 1: From [DemoCube](../blob/master/apps/DemoCube/main.scm)'s custom rendering function

    (glFrustum -1.0 1.0 -1.0 1.0 1.5 20.0)