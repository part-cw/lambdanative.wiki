# [(graph-linearstyle g p o d t l)](../blob/master/modules/graph/graph.scm)

Routine to modify the style of all subsequent linear axes. If you want to use standard axes you don’t need to call this function. 

Precision specifies the maximum possible number of significant digits printed on the axes. Setting it high gives you the ability to do very fine scales (.9999976 - 1.0000000, for example). Setting it low prevents floating point deviations from showing up on your graphs. A value of 4 (the startup value) is probably the lowest value you will have to choose, and is a good compromise for standard graphs.

Numoff controls at which tick the numbering begins. To start axis numbering at the first tick, set it to 1.

Numdist controls the distance of the numbers from the end of the ticks. The numbers are placed (fontsize/10)*numdist points away from the ends of the ticks. Numdist=5 (the default value) is usually satisfactory.

Tnposition is used to control which side of the axis the tick marks protrude, and which side of the axis the numbers are on. The current choices are:

1. ticks left of (below) the axis,numbers left (below).
2. ticks through the axis, numbers left (below) 
3. ticks right (above) the axis, numbers left (below)
4. ticks right of (above) the axis, numbers right (above)
5. ticks through, numbers right (above)
6. ticks left (below), numbers right (above)

Ticlen allows you to choose the length of the tickmarks on either side of the axis in units of 1/72 inch. A good standard is 5 (the startup value), creating ticks of length 5 for tickmarks on each side of the axis.

|Parameter | Description |
|--------|-------------|
| g | graph context |
| p | precision |
| o | numoff |
| d | numdist |
| t | tnposition |
| l | ticlen |

### Example

```
(graph-linearstyle g 4 0 5 1 5)
```
