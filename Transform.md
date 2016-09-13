# `Transform` class.  
Handled internally. May be imported by `require ( "multitouch.transform" )`  
Used for 2d geometric transformations.  

## Methods:  
- `.new (  )`  
Creates a new transform object with specified parameters.   
Returns: new `gesture` object.  
- `:set ( x, y, a, sx, sy, ox, oy, kx, ky )`  
Sets transform parameters to specified values (optional, old value is used if not provided).  
Returns: nothing.
- `:update ( )`  
Updates cache of internal transformation variables. Should be used after manually editing fields.  
- `:inverse ( x, y )`  
Performs inverse transformation (world to local) of coordinates pair using transform data.  
Returns: transformed `x, y` pair.  
- `:forward ( x, y )`  
Performs forward transformation (local to world) of coordinates pair using transform data.  
Returns: transformed `x, y` pair.  

## Fields:
- `x`  
X coordinate.  
- `y`  
Y coordinate.  
- `a`  
Angle.  
- `sx`  
Scale by X axis.  
- `sy`  
Scale by Y axis.  
- `ox`  
Origin X coordinate. A.k.a pivot point.  
- `oy`  
Origin Y coordinate.  
- `kx`  
Shearing factor by X axis.  
- `ky`  
Shearing factor by Y axis.  
