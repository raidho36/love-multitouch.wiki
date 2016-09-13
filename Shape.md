#`Shape` class  
Referenced by `Multitouch.Shape`.  
Handles hit testing.  

## Methods:  
- `.new ( type, group, x, y, a, b )`  
Creates new shape object.   
Valid shape types: `rect`, `circle`, `poly`.  
Valid groups: [`group`](https://github.com/raidho36/love-multitouch/wiki/Group) object, `group.id`, `nil`.  
    Additional parameters `a, b`:  
    - `rect`: `width, height`  
    - `circle`: `radius, nil`  
    - `poly`: `{ x1, y1, x2, y2,.. [closed = false]}, nil`  
    Passing a table of points with `closed` field set to `true` will automatically close the polygon.  
Returns: hit test `shape` object.  
- `:delete ( )`  
Deletes object without producing garbage. Alternatively, may be left alone for GC.  
Returns: nothing.  
- `:setGroup ( group )`  
Changes object group. Valid groups: [`group`](https://github.com/raidho36/love-multitouch/wiki/Group) object, `group.id`, `nil`.  
Returns: nothing.  
- `:hitTest ( x, y )`  
Performs hit test.   
Returns: `group` field if hits, `nil` otherwise.  

## Fields:  
- `type`  
Shape type.  
Valid shape types: `rect`, `circle`, `poly`. Should only be used for reference.  
- `group`  
The `group.id` value this shape belongs to. Value `0` indicates nil [group](https://github.com/raidho36/love-multitouch/wiki/Group).  
- `z`  
Depth within parent [layer](https://github.com/raidho36/love-multitouch/wiki/Layer) object.  
- `transform`  
The [`transform`](https://github.com/raidho36/love-multitouch/wiki/Transform) object used for geometrical transformations of this shape. Can not function without one.  

## Subclass-specific methods and fields:  
### `ShapeCircle`  
- `:setRadius ( radius )`  
Sets shape radius to specified value, in pixels.  
Returns: nothing.  
- `r`  
Radius of the circle, squared - for internal convenience.  

### `ShapeRect`  
- `:setDimensions ( width, height )`  
Sets shape dimensions to specified values, in pixels.  
Returns: nothing.  
- `w`  
Width of the rectangle, halved - for internal convenience.  
- `h`  
Height of the rectangle, halved - for internal convenience.   

### `ShapePoly`  
- `:setPoint ( i, x, y )`  
Sets point number `i` to specified coordinates.   
Returns: nothing.  
- `:setPointCount ( i )`  
Sets internal array length to fit polygon of specified size.  
Returns: nothing.  
- `poly[ ]`  
Array holding coordinates of points in `x1, y1, x2, y2,..` format. 0th element stores polygon length, doubled - for internal convenience. Unary length operator `#` should not be used if FFI is loaded.  

## Remarks:  
- Setting shape dimensions for rectangle and circle produces identical results as applying scale to its transform. While transformation might change arbitrarily, it is useful to keep original shape parameters.  
- Polygon must constitute a counter-clockwise defined convex hull. That is, starting at any line segment, the next segment must bend to the left. Concave polygon will exhibit detection glitches (it will effectively clip itself along line segments into convex hull smaller than original shape), and clockwise defined polygon will always fail hit testing.  
- Polygon may be closed or open one. Closed polygon has its last point being duplicate of its first. For open polygon, its hit test are will extend through the opening into infinity, or until extended lines meet.  
