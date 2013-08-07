# Module: [scheduler](../blob/master/modules/scheduler)
The scheduler module provides a task scheduler. It's purpose is to manage and run plugins.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(instance-setvar! store instance name val)](Function-397) | Set variable in an instance plugin |
| [(instance-refvar store instance name . fback)](Function-398) | Returns a set variable from a plugin |
| [(make-instance store instance plugin . config)](Function-406) | Make an instance of a loaded plugin |
| [(instance-delete store instance)](Function-407) | Deletes the specified instance (and runs its end hook). _Won't work while a case is running_ |
| [(plugin-register name start casestart run caseend end ptype)](Function-413) | Register a plugin so applications can make instances of it |
| [(scheduler-startcase store name)](Function-420) | Marks the beginning of a patient case |
| [(scheduler-endcase store)](Function-421) | Marks the end of a patient case |
| [(scheduler-init . timefunc)](Function-422) | Runtime initialization of all instances |
| [(scheduler-iterate . guiwaveproc)](Function-423) | Runtime iteration on all instances |
| [(scheduler-cleanup)](Function-424) | Runtime cleanup on all instances |
| [(log-rollcase store)](Function-425) | Rolls logfiles at start of cases to get a separate log for each case |