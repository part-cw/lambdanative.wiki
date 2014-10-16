# [(main p1 p2 p3 . px)](../blob/master/modules/eventloop/eventloop.scm)
main defines the structure of programs, with initiation, main loop and termination functions, as well as optional suspension and resume functions for some mobile platforms.

|Parameter | Description |
|:--------:|-------------|
| p1 | Function to be run before main loop is initialized, e.g. GUI setup |
| p2 | Main loop function, which is called constantly throughout the application's life |
| p3 | Function to be run when the application is to be terminated |
| _p4_ | Optional: Function, which is called when the application is suspended (e.g. to disable gui rendering) | 
| _p5_ | Optional: Function, which is called when the application is resumed (e.g. to re-establish gui rendering) | 

### Example
For an example please see the bottom of either [apps/DemoHelloWorld/main.scm](../blob/master/apps/DemoHelloWorld/main.scm) or [apps/uSquish/main.scm](../blob/master/apps/uSquish/main.scm)
