# Module: [scheduler](../blob/master/modules/scheduler)
The scheduler module provides a task scheduler. It's purpose is to manage and run plugins.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(instance-setvar! store instance name val)](instance-setvar!) | Set variable in an instance plugin |
| [(instance-refvar store instance name . fback)](instance-refvar) | Returns a set variable from a plugin |
| [(make-instance store instance plugin . config)](make-instance) | Make an instance of a loaded plugin |
| [(instance-delete store instance)](instance-delete) | Deletes the specified instance (and runs its end hook). _Won't work while a case is running_ |
| [(plugin-register name start casestart run caseend end ptype)](plugin-register) | Register a plugin so applications can make instances of it |
| [(scheduler-startcase store name)](scheduler-startcase) | Marks the beginning of a patient case |
| [(scheduler-endcase store)](scheduler-endcase) | Marks the end of a patient case |
| [(scheduler-init . timefunc)](scheduler-init) | Runtime initialization of all instances |
| [(scheduler-initialized?)](scheduler-initialized?) | Check if scheduler is already initialized |
| [(scheduler-iterate . guiwaveproc)](scheduler-iterate) | Runtime iteration on all instances |
| [(scheduler-cleanup)](scheduler-cleanup) | Runtime cleanup on all instances |
| [(log-rollcase store)](log-rollcase) | Rolls logfiles at start of cases to get a separate log for each case |
