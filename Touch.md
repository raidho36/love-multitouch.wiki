# `Touch` class.  
Handled internally. May be imported by `require ( "multitouch.touch" )`  
Stores touch-related data. Doesn't actually do anything.

## Methods:  
- `.new ( x, y, dx, dy, pressure, taps, timer, held, pressed, released )`  
Creates a new `touch` with specified parameters (optional, sensible defaults used if none provided).   
Returns: new `touch` object.  
- `:delete ( )`  
Deletes object without producing garbage. Alternatively, may be left alone for GC.  
Returns: nothing.  
- `:set ( x, y, dx, dy, pressure, taps, timer, held, pressed, released )`  
Sets `touch` to specified values (optional, old value is used if not provided).  
Returns: nothing.  

## Fields:
- `group`  
The `id` of a [group](https://github.com/raidho36/love-multitouch/wiki/Group) this touch has landed onto.  
- `x`  
X coordinate on the screen.  
- `y`  
Y coordinate on the screen.
- `dx`  
Delta X coordinate.  
- `dy`  
Delta Y coordinate.  
- `pressure`  
Pressure of the touch. If screen doesn't have pressure sensor, this is set to `1`.
- `taps`  
Number of consecutive taps in rapid succession in close proximity to the last one. Adjusted by `doubleTapDist` and `doubleTapTime` config settings.  
- `timer`  
Amount of time elapsed since it was last pressed or released.  
- `held`  
Indicates if the touch is currently being held.  
- `pressed`  
Indicates if the touch have just been pressed. Will reset on the next update cycle.  
- `released`  
Indicates if the touch have just been released. Will reset on the next update cycle.  