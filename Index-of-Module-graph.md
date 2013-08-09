# Module: [graph](../blob/master/modules/graph)

The `graph` module is a Scheme-based implementation of the public domain C-Graph vector
plotting library. It is intended for generation of scientific graphs. The engine is
designed to support multiple output backends. Currently only PDF is implemented.

Simple examples of usage can be found [here](../blob/master/modules/graph/examples).

### Functions in this module:

| Function | Short Description |
|:--------:|-------------------|
| [(graph? g)](Function-21) | Return `#t` if argument is a graph, `#f` otherwise |
| [(graph-aorigin g x y)](Function 470) | Sets page origin in inches |
| [(graph-axisenable g a n)](Function 471) | Toggles rendering of axis and numbers |
| [(graph-box g x1 y1 x2 y2)](Function 472) | Inserts a box with corners (x1,y1) and (x2,y2)  |
| [(graph-circle g x y r)](Function 473) | Inserts a circle at (x,y) of radius r |
| [(graph-clear g)](Function-19) | Clear elements in a graph context |
| [(graph-closepathstroke g)](Function 474) | Closes current path and strokes it |
| [(graph-color g c)](Function 475) | _placeholder, please expand!_ |
| [(graph-dash g t m)](Function 476) | _placeholder, please expand!_ |
| [(graph-font g fn fs)](Function 477) | _placeholder, please expand!_ |
| [(graph-frame g)](Function 478) | _placeholder, please expand!_ |
| [(graph-htextcenter g x y s)](Function 479) | _placeholder, please expand!_ |
| [(graph-htextleft g x y s)](Function 480) | _placeholder, please expand!_ |
| [(graph-htextright g x y s)](Function 481) | _placeholder, please expand!_ |
| [(graph-line g x1 y1 x2 y2)](Function 482) | _placeholder, please expand!_ |
| [(graph-linearstyle g p o d t l)](Function 483) | _placeholder, please expand!_ |
| [(graph-lineto g x y)](Function 484) | _placeholder, please expand!_ |
| [(graph-linewidth g w)](Function 485) | _placeholder, please expand!_ |
| [(graph-logstyle g a b c d e f)](Function 486) | _placeholder, please expand!_ |
| [(graph-marker g x y t s)](Function 487) | _placeholder, please expand!_ |
| [(graph-mesh g)](Function 488) | _placeholder, please expand!_ |
| [(graph-moveto g x y)](Function 489) | _placeholder, please expand!_ |
| [(graph-new w h . xtra)](Function-20) | Create a new graph context |
| [(graph-output g type . xtra)](Function-22) | Render a graph |
| [(graph-reset g)](Function-18) | Reset a graph context |
| [(graph-rgbcolor gh r g b)](Function 490) | _placeholder, please expand!_ |
| [(graph-rlineto g x y)](Function 491) | _placeholder, please expand!_ |
| [(graph-rmoveto g x y)](Function 492) | _placeholder, please expand!_ |
| [(graph-rorigin g x y)](Function 493) | _placeholder, please expand!_ |
| [(graph-setcoord g t)](Function 494) | _placeholder, please expand!_ |
| [(graph-solidbox g x1 y1 x2 y2)](Function 495) | _placeholder, please expand!_ |
| [(graph-solidcircle g x y r)](Function 496) | _placeholder, please expand!_ |
| [(graph-solidtriangle g x1 y1 x2 y2 x3 y3)](Function 497) | _placeholder, please expand!_ |
| [(graph-stroke g)](Function 498) | _placeholder, please expand!_ |
| [(graph-triangle g x1 y1 x2 y2 x3 y3)](Function 499) | _placeholder, please expand!_ |
| [(graph-vtextbottom g x y s)](Function 500) | _placeholder, please expand!_ |
| [(graph-vtextcenter g x y s)](Function 501) | _placeholder, please expand!_ |
| [(graph-vtexttop g x y s)](Function 502) | _placeholder, please expand!_ |
| [(graph-xaxis g)](Function 503) | _placeholder, please expand!_ |
| [(graph-xlabel g v)](Function 504) | _placeholder, please expand!_ |
| [(graph-xlinear g a b c d e f)](Function 505) | _placeholder, please expand!_ |
| [(graph-xlog g a b c d)](Function 506) | _placeholder, please expand!_ |
| [(graph-yaxis g)](Function 507) | _placeholder, please expand!_ |
| [(graph-ylabel g v)](Function 508) | _placeholder, please expand!_ |
| [(graph-ylinear g a b c d e f)](Function 509) | _placeholder, please expand!_ |
| [(graph-ylog g a b c d)](Function 510) | _placeholder, please expand!_ |
