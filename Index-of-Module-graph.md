# Module: [graph](../blob/master/modules/graph)

The `graph` module is a Scheme-based implementation of the public domain C-Graph vector
plotting library. It is designed for generation of scientific graphs. The engine is
designed to support multiple output formats. Currently only PDF is implemented.

### Functions in this module:

| Function | Short Description |
|:--------:|-------------------|
| [(graph-reset g)](Function-18) | _placeholder, please help expand!_ |
| [(graph-clear g)](Function-19) | _placeholder, please help expand!_ |
| [(graph-new w h . xtra)](Function-20) | _placeholder, please help expand!_ |
| [(graph? g)](Function-21) | _placeholder, please help expand!_ |
| [(graph-output g type . xtra)](Function-22) | _placeholder, please help expand!_ |
| (graph-rmoveto g x y) | move pen to new relative position |
| (graph-rlineto g x y)  | draw line to new relative position |
| (graph-moveto g x y) | move pen to new absolute position |
| (graph-lineto g x y)  | draw line to new absolute position |
| (graph-closepathstroke g) | close current path and stroke it |
| (graph-stroke g) | stroke current path |
| (graph-linewidth g w) | set path line width |
| (graph-dash g t m) | set path dash pattern |
| (graph-rorigin g x y)  | set new pen origin to new relative position |
| (graph-aorigin g x y) | set origin to new absolute position |
| (graph-setcoord g t)  |  _placeholder, please help expand!_ |
| (graph-linearstyle g p o d t l) | set style of linear axis |
| (graph-logstyle g a b c d e f)  | set style of logarithmic axis |
| (graph-axisenable g a n) | enable axis rendering |
| (graph-rgbcolor gh r g b)  | set pen color by RGB tuple |
| (graph-color g c)  | set pen by named color |
| (graph-xlog g a b c d)  | setup X log axis |
| (graph-ylog g a b c d)  | setup Y log axis |
| (graph-mesh g)   | set graph mesh |
| (graph-font g fn fs)  | select graph font |
| (graph-xlinear g a b c d e f)  | setup x linear axis |
| (graph-ylinear g a b c d e f)  | setup y linear axis |
| (graph-xaxis g)  | insert X axis |
| (graph-yaxis g)  | insert Y axis |
| (graph-xlabel g v)   | set X axis label |
| (graph-ylabel g v)   | set Y axis label |
| (graph-marker g x y t s)  | set marker |
| (graph-frame g)   | draw frame |
| (graph-htextleft g x y s) | draw left-aligned horizontal text |
| (graph-htextright g x y s)   | draw right-aligned horizontal text |
| (graph-htextcenter g x y s) | draw centered horizontal text |
| (graph-vtexttop g x y s)  | draw top-aligned vertical text |
| (graph-vtextbottom g x y s)  | draw bottom-aligned vertical text |
| (graph-vtextcenter g x y s)  | draw centered vertical text |
| (graph-line g x1 y1 x2 y2) | draw line between points |
| (graph-circle g x y r)   | draw circle |
| (graph-solidcircle g x y r)    | draw filled circle |
| (graph-box g x1 y1 x2 y2)     | draw box |
| (graph-solidbox g x1 y1 x2 y2)  | draw filled box |  
| (graph-triangle g x1 y1 x2 y2 x3 y3) | draw triangle |
| (graph-solidtriangle g x1 y1 x2 y2 x3 y3) | draw solid triangle |

