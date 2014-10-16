# Module: [eventloop](../blob/master/modules/eventloop)
The eventloop module defines the structure of programs, with initiation, main loop and termination functions, as well as optional suspension and resume functions for some mobile platforms. It is **REQUIRED** for all non-standalone applications. 

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(event-push t x y)](event-push) | Insert a fake event into the runloop |
| [(make-window w h)](make-window) | Changes default window size and prevents application from going full screen |
| [(main p1 p2 p3 . px)](main) | The declaration structure of all non-standalone applications |
| [(terminate)](terminate) |  Tell the main program loop to exit nicely |
