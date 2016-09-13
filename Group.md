# `Group` class  
Referenced by `Multitouch.Group`.  
Stores group-related data. Doesn't actually do anything.

## Methods:  
- `.new ( [name] )`  
Creates a new group with specified `name` (optional).  
Returns: new `group` object.  
- `:delete ( )`  
Deletes object without producing garbage. Alternatively, may be left alone for GC.  
Returns: nothing.  

## Fields:  
- `name`  
Name passed during creation. May be changed arbitrarily by the user or not exist altogether.  
- `id`  
Automatically generated unique identification number. Should not be altered.
- `count`  
Stores amount of currently present group-specific simultaneous touches.  
- `present[ ]`  
Stores currently present group-specific [`touches`](https://github.com/raidho36/love-multitouch/wiki/Touch) in `id/touchObject` pairs.  
- `past[ ]`  
Stores imprints of released group-specific [`touches`](https://github.com/raidho36/love-multitouch/wiki/Touch) in `id/touchObject` pairs. Their lifetime is limited and once it exceeds `doubleTapTime` the touch is permanently deleted.  
- `gesture`  
Stores reference to currently active group-specific [`gesture`](https://github.com/raidho36/love-multitouch/wiki/Gesture), if any, `nil` otherwise.  
- `callbacks`  
Stores reference to [`callbacks`](https://github.com/raidho36/love-multitouch/wiki/Callbacks) object. Can not function without one.  

## Events:  
Event handler callback is called as following: `callback ( event, source, object )`.  
`event` is event name. `source` is origin of event, i.e. `group` object. `object` is the entity that triggered the event, i.e. `touch` or `gesture` object.  
Following event handler functions can be registered to `callbacks` object:  
- `touchpressed`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered on `touch` press within a group shape.  
- `touchreleased`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered on `touch` release within a group shape. Touch object data will only remain valid during event.  
- `touchmoved`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered on `touch` move within a group shape. If `forceUpdate` is set, this will be triggered every update cycle. If `dropMoved` is set, this will only trigger once every update cycle.  
- `touchheld`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered when `touch` has been held down for `holdTime` seconds within a group shape.   
- `touchenter`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered when `touch` has entered the group.  
- `touchleave`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered when `touch` has left the group.  
- `gesturestart`: [`gesture`](https://github.com/raidho36/love-multitouch/wiki/Gesture)  
Triggered when second touch is pressed while the first one have not yet been released, all within a group shape.  
- `gesturestop`: [`gesture`](https://github.com/raidho36/love-multitouch/wiki/Gesture)  
Triggered when either of two touches attached to the `gesture` is released. Gesture object data will only remain valid during event.  
- `gestureupdate`: [`gesture`](https://github.com/raidho36/love-multitouch/wiki/Gesture)  
Triggered when either of two touches attached to the `gesture` have been updated.  

## Remarks:  
- `touchpressed` and `touchreleased` events do not trigger `touchenter` and `touchleave` events respectively, and vice versa.  
- `touchheld` event will not get triggered unless it's the same group the touch originally pressed.   
- `gesturestop` is not triggered when touch leaves the group area to which it originally belonged. Gesture will continue to exist and receive updates for as long as either of its attached touches are held down.  
- During `multitouch` object initialization, a group is created and assigned `id = 0`. This group is a substitute for "no group" special case, and is called "nil group".  
- All [touches](https://github.com/raidho36/love-multitouch/wiki/Touch) that didn't went to a normal group, go to nil group. If a [shape](https://github.com/raidho36/love-multitouch/wiki/Shape) object has `nil` group assigned, then parent layer will discard its hit test result as fail. This results in this shape clipping pieces of layer underneath it.  
