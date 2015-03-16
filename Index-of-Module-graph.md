# Module: [graph](../blob/master/modules/graph)

The `graph` module is a Scheme-based implementation of the public domain C-Graph vector
plotting library. It is intended for generation of scientific graphs. The engine is
designed to support multiple output backends. Currently only PDF or SVG are implemented.

Simple examples of usage can be found in [modules/graph/examples](../blob/master/modules/graph/examples).

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(graph? g)](graph?) | Return `#t` if argument is a graph, `#f` otherwise |
| [(graph-aorigin g x y)](graph-aorigin) | Sets page origin in inches |
| [(graph-axisenable g a n)](graph-axisenable) | Toggles rendering of axis and numbers |
| [(graph-box g x1 y1 x2 y2)](graph-box) | Inserts a box with corners (x1,y1) and (x2,y2)  |
| [(graph-circle g x y r)](graph-circle) | Inserts a circle at (x,y) of radius r |
| [(graph-clear g)](graph-clear) | Clear elements in a graph context |
| [(graph-closepathstroke g)](graph-closepathstroke) | Closes current path and strokes it |
| [(graph-color g c)](graph-color) | Sets the current pen color |
| [(graph-dash g t p)](graph-dash) | Sets the line type |
| [(graph-font g fn fs)](graph-font) | Sets font for text rendering |
| [(graph-frame g)](graph-frame) | Draws an axis frame |
| [(graph-htextcenter g x y s)](graph-htextcenter) | Draws centered horizontal text |
| [(graph-htextleft g x y s)](graph-htextleft) | Draws left-aligned horizontal text |
| [(graph-htextright g x y s)](graph-htextright) | Draws right-aligned horizontal text |
| [(graph-line g x1 y1 x2 y2)](graph-line) | Draw line between points |
| [(graph-linearstyle g p o d t l)](graph-linearstyle) | Sets style of linear axes |
| [(graph-lineto g x y)](graph-lineto) | Draw invisible line from current pen position |
| [(graph-linewidth g w)](graph-linewidth) | Sets the width of lines |
| [(graph-logstyle g n t d p l l10)](graph-logstyle) | Sets style of logarithmic axes |
| [(graph-marker g x y t s)](graph-marker) | Draws a marker |
| [(graph-mesh g)](graph-mesh) | Draws a graph mesh |
| [(graph-moveto g x y)](graph-moveto) | Moves pen position |
| [(graph-new w h . s)](graph-new) | Creates a new graph context |
| [(graph-output g type . filename)](graph-output) | Renders a graph |
| [(graph-reset g)](graph-reset) | Resets a graph context |
| [(graph-rgbcolor g r g b))](graph-rgbcolor) | Sets the current pen color as RGB |
| [(graph-rlineto g x y)](graph-rlineto) | Draws relative to current pen position |
| [(graph-rmoveto g x y)](graph-rmoveto) | Moves relative to current pen position |
| [(graph-rorigin g x y)](graph-rorigin) | Sets origin relative to current origin |
| [(graph-setcoord g t)](graph-setcoord) | Selects active coordinate system |
| [(graph-solidbox g x1 y1 x2 y2)](graph-solidbox) | Draws a filled box |
| [(graph-solidcircle g x y r)](graph-solidcircle) | Draws a filled circle |
| [(graph-solidtriangle g x1 y1 x2 y2 x3 y3)](graph-solidtriangle) | Draws a filled triangle |
| [(graph-stroke g)](graph-stroke) | Strokes the current path |
| [(graph-triangle g x1 y1 x2 y2 x3 y3)](graph-triangle) | Draws an open triangle |
| [(graph-vtextbottom g x y s)](graph-vtextbottom) | Draws vertical bottom-aligned text |
| [(graph-vtextcenter g x y s)](graph-vtextcenter) | Draws vertical centered text |
| [(graph-vtexttop g x y s)](graph-vtexttop) | Draws vertical top-aligned text |
| [(graph-xaxis g)](graph-xaxis) | Draws an X axis |
| [(graph-xlabel g v)](graph-xlabel) | Sets the X axis label |
| [(graph-xlinear g sze min max ofs tic num)](graph-xlinear) | Creates a linear X axis |
| [(graph-xlog g sze min max ofs)](graph-xlog) | Creates a logarithmic X axis |
| [(graph-yaxis g)](graph-yaxis) | Draws a Y axis |
| [(graph-ylabel g s)](graph-ylabel) | Sets the Y axis label |
| [(graph-ylinear g sze min max ofs tic num)](graph-ylinear) | Creates a linear Y axis |
| [(graph-ylog g sze min max ofs)](graph-ylog) | Creates a logarithmic Y axis |
