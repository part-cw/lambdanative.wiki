# [(graph-xlog g size min max offset)](../blob/master/modules/graph/graph.scm)

This function creates a logarithmic axis of the current style.

|Parameter | Description |
|--------|-------------|
| g | graph context |
| size | size of axis in inches |
| min  | origin of axis (must be positive) |
| max | end of axis |
| offset | how far (in inches) the axis is from the origin of the other axis |

### Example

```
(graph-xlog g 4.0 100. 10000. -0.1)
```
