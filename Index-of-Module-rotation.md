# Module: [rotation](../blob/master/modules/rotation)

Provides platform orientation in quaternions on Android and iOS devices.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(rotation-x)](rotation-x-y-z-w) | Returns x*sin(θ/2) |
| [(rotation-y)](rotation-x-y-z-w) | Returns y*sin(θ/2) |
| [(rotation-z)](rotation-x-y-z-w) | Returns z*sin(θ/2) |
| [(rotation-w)](rotation-x-y-z-w) | Returns z*sin(θ/2) |
| [(rotation-z)](rotation-x-y-z-w) | Returns cos(θ/2) |
| [(rotation-accuracy)](rotation-accuracy) | Returns estimated heading accuracy (in radians, only Android) (-1 if unavailable) |

For more see: 

https://developer.android.com/reference/android/hardware/SensorEvent#sensor.type_rotation_vector-: 

https://developer.apple.com/documentation/accelerate/working_with_quaternions