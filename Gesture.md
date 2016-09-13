# `Gesture` class   
Handled internally. May be imported by `require ( "multitouch.gesture" )`  
Stores and updates gesture-related data.  

## Methods:  
- `.new ( touchA, touchB )`  
Creates a new gesture object and attaches `touchA` and `touchB` to it.  
Returns: new `gesture` object.  
- `:delete ( )`  
Deletes object without producing garbage. Alternatively, may be left alone for GC.  
Returns: nothing.  
- `:update ( )`  
Updates gesture values according to attached touches positions.  
Returns: nothing.  

## Fields:  
- `a`  
Reference to first [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch) object.  
- `b`  
Reference to second [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch) object.  
- `x`  
Average X coordinate on the screen between attached touches.  
- `y`  
Average Y coordinate on the screen between attached touches.
- `angle`  
Anglular difference in gesture position since it was detected.  
- `distance`  
Magnitude difference in gesture position since it was detected.  
- `orig_angle`  
Absolute angle of the gesture at the moment it was detected.  
- `orig_distance`  
Absolute magnitude of the gesture at the moment it was detected.  
