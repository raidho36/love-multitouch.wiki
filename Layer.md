# `Layer` class    
Referenced by `Multitouch.Layer`.  
Acts as a hierarchy-supporting structure for individual hit test shapes.  

## Methods:  
- `.new ( )`  
Creates a new layer.  
Returns: new `layer` object.  
- `:delete ( dontDeleteShapes )`  
Deletes object without producing garbage. Deletion is carried out recursively, so everything within the layer is also deleted. If `dontDeleteShapes` flag is set, deletion operation will not call `:delete ( )` on individual shapes, allowing to use them elsewhere. Alternatively, may be left alone for GC.  
Returns: nothing.  
- `:insert ( object, z )`  
Inserts provided object (`layer` or [`shape`](https://github.com/raidho36/love-multitouch/wiki/Shape)) at depth `z`.  
Returns: nothing.  
- `:remove ( object )`  
Removes provided object (`layer` or [`shape`](https://github.com/raidho36/love-multitouch/wiki/Shape)) from the layer.  
Returns: nothing.  
- `:swapDepth ( objectA, objectB );   :swapDepth ( object, z )`  
Swaps `objectA` and `objectB` depth-wise. If second argument is a number, sets specified `z` to `object`.  
Returns: nothing.  
- `:sort ( )`  
Peforms depth sorting.  
Returns: nothing.  
- `:sortAll ( )`  
Performs recursive depth sorting. Called automatically on `rootlayer`. Doesn't actually sort unless it's necessary.  
Returns: nothing.  
- `:hitTest ( x, y )`  
Performs hit testing on everything inside it.  
Returns: `id` of group if hits, `nil` otherwise.  

## Fields:  
- `z`  
Depth within parent layer object.  
- `transform`  
The [`transform`](https://github.com/raidho36/love-multitouch/wiki/Transform) object used for geometrical transformations of this layer. Can not function without one.  
- `children[ ]`  
Array that stores references to all objects inserted into the layer, sorted by depth. 0th element contains array length.  
