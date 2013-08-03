# Module: [eventloop](../blob/master/modules/eventloop)
The eventloop module is **REQUIRED** for all non-standalone applications. It defines the structure of programs, with initiation, main loop and termination functions, as well as optional suspension and resume functions for some mobile platforms.

### Functions in this module:

| Function | Short Description |
|:--------:|-------------------|
| [(event-push t x y)](Function-13) | Insert a fake event into the runloop |
| [(make-window w h)](Function-15) | Changes default window size and prevents application from going full screen |
| [(main p1 p2 p3 . px)](Function-16) | The declaration structure of all non-standalone applications |
| [(terminate)](Function-17) |  Tell the main program loop to exit nicely |
