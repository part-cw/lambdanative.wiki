# Module: [graph](../blob/master/modules/graph)

The `graph` module is a Scheme-based implementation of the public domain C-Graph vector
plotting library. It is intended for generation of scientific graphs. The engine is
designed to support multiple output backends. Currently only PDF is implemented.

Simple examples of usage can be found [here](../blob/master/modules/graph/examples).

### Functions in this module:

| Function | Short Description |
|:--------:|-------------------|
| [(graph-reset g)](Function-18) | Reset a graph context |
| [(graph-clear g)](Function-19) | Clear elements in a graph context |
| [(graph-new w h . xtra)](Function-20) | Create a new graph context |
| [(graph? g)](Function-21) | Return `#t` if argument is a graph, `#f` otherwise |
| [(graph-output g type . xtra)](Function-22) | Render a graph |
| (graph-rmoveto g x y) | Move pen to new relative position |
| (graph-rlineto g x y)  | Draw line to new relative position |
| (graph-moveto g x y) | Move pen to new absolute position |
| (graph-lineto g x y)  | Draw line to new absolute position |
| (graph-closepathstroke g) | Close current path and stroke it |
| (graph-stroke g) | Stroke current path |
| (graph-linewidth g w) | Set path line width |
| (graph-dash g t m) | Set path dash pattern |
| (graph-rorigin g x y)  | Set new pen origin to new relative position |
| (graph-aorigin g x y) | Set origin to new absolute position |
| (graph-setcoord g t)  |  _placeholder, please help expand!_ |
| (graph-linearstyle g p o d t l) | Set style of linear axis |
| (graph-logstyle g a b c d e f)  | Set style of logarithmic axis |
| (graph-axisenable g a n) | Enable axis rendering |
| (graph-rgbcolor gh r g b)  | Set pen color by RGB tuple |
| (graph-color g c)  | Set pen by named color |
| (graph-xlog g a b c d)  | Setup X log axis |
| (graph-ylog g a b c d)  | Setup Y log axis |
| (graph-mesh g)   | Set graph mesh |
| (graph-font g fn fs)  | Select graph font |
| (graph-xlinear g a b c d e f)  | Setup x linear axis |
| (graph-ylinear g a b c d e f)  | Setup y linear axis |
| (graph-xaxis g)  | Insert X axis |
| (graph-yaxis g)  | Insert Y axis |
| (graph-xlabel g v)   | Set X axis label |
| (graph-ylabel g v)   | Set Y axis label |
| (graph-marker g x y t s)  | Insert marker |
| (graph-frame g)   | Draw graph frame |
| (graph-htextleft g x y s) | Draw left-aligned horizontal text |
| (graph-htextright g x y s)   | Draw right-aligned horizontal text |
| (graph-htextcenter g x y s) | Draw centered horizontal text |
| (graph-vtexttop g x y s)  | Draw top-aligned vertical text |
| (graph-vtextbottom g x y s)  | Draw bottom-aligned vertical text |
| (graph-vtextcenter g x y s)  | Draw centered vertical text |
| (graph-line g x1 y1 x2 y2) | Draw line between points |
| (graph-circle g x y r)   | Draw circle |
| (graph-solidcircle g x y r)    | Draw filled circle |
| (graph-box g x1 y1 x2 y2)     | Draw box |
| (graph-solidbox g x1 y1 x2 y2)  | Draw filled box |  
| (graph-triangle g x1 y1 x2 y2 x3 y3) | Draw triangle |
| (graph-solidtriangle g x1 y1 x2 y2 x3 y3) | Draw solid triangle |
