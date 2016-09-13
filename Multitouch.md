# `Multitouch` class    
Imported by `require ( "multitouch" )`.  
Backbone structure of the library. Handles all inputs and events.  

## Methods:
- `.new ( )`  
Creates new multitouch control object.  
Returns: `multitouch` object.  
- `:hookUpdates ( )`  
Hooks up update functions to respective `love.*` functions.   
There are no facilities to undo this operation. Should be called after all these functions have been defined.  
Returns: nothing.  
- `:touchpressed ( id, x, y, dx, dy, pressure )`  
Should be called from respective `love.*` function.  
Returns: nothing.  
- `:touchreleased ( id, x, y, dx, dy, pressure )`  
Should be called from respective `love.*` function.  
Returns: nothing.  
- `:touchmoved ( id, x, y, dx, dy, pressure )`  
Should be called from respective `love.*` function.  
Returns: nothing.  
- `:update ( dt )`  
Should be called from the **beginning** of respective `love.*` function.  
Returns: nothing.  
- `:postupdate( dt )`  
Should be called from the **end** of respective `love.*` function.  
Returns: nothing.  
- `:resetInput ( )`  
Resets all input data to a blank state. This is used when game gained or lost focus, to prevent input from "hanging" in certain state.  
Returns: nothing.  
- `:insertGroup ( group )`  
Inserts provided [`group`](https://github.com/raidho36/love-multitouch/wiki/Group) object into internal table for the reference. Attempting using new group before it is inserted will result in crash.  
Returns: nothing.  
- `:removeGroup ( group )`  
Removes provided [`group`](https://github.com/raidho36/love-multitouch/wiki/Group) object form internal table. The group can no longer be used by touch hit area shapes, not handling this will result in crash.  
Returns: nothing.  

## Fields:  
- `Shape`  
Reference to [`Shape`](https://github.com/raidho36/love-multitouch/wiki/Shape) class.  
- `Layer`  
Reference to [`Layer`](https://github.com/raidho36/love-multitouch/wiki/Layer) class.  
- `Group`   
Reference to [`Group`](https://github.com/raidho36/love-multitouch/wiki/Group) class.  
- `config[ ]`  
Table holding configuration for this multitouch object.  
    - `maxTouches`   
    default: `5`  
    Specifies maximum amount of simultaneous touches to be processed. Further touches will be dropped, `maxtouches` event will be generated.  
    - `doubleTapDist`   
    default: `160 * 0.2 * love.window.getPixelScale ( )`  
    Specifies maximum distance in pixels at which consecutive touch may increase its `taps` count.  
    - `doubleTapTime`  
    default: `0.2`  
    Specifies maximum time in seconds at which consecutive touch may increase its `taps` count.  
    - `holdTime`  
    default: `0.2`  
    Specifies time in seconds required to trigger touch's `held` state.  
    - `forceUpdate`  
    default: `false`  
    Force updates for touches that have not moved. If a hit test shape moved, a touch object needs to carry out hit test again to detect possible changes, this only happens during update.  
    - `dropMoved`  
    default: `false`  
    Drop updates for touches that received multiple update events since last frame. Data is accumulated for each received event and a single update is triggered at next update cycle.  
- `touch[ ]`  
Table holding data about fullscreen touches.  
    - `count`  
    Stores amount of currently present simultaneous touches.  
    - `present[ ]`  
    Stores currently present [`touches`](https://github.com/raidho36/love-multitouch/wiki/Touch) in `id/touchObject` pairs.  
    - `past[ ]`  
    Stores imprints of released [`touches`](https://github.com/raidho36/love-multitouch/wiki/Touch) in `id/touchObject` pairs. Their lifetime is limited and once it exceeds `doubleTapTime` the touch is permanently deleted.  
- `group[ ]`  
Stores inserted [`groups`](https://github.com/raidho36/love-multitouch/wiki/Group) in `id/groupObject` pairs.  
- `gesture[ ]`  
Stores all currently active [`gestures`](https://github.com/raidho36/love-multitouch/wiki/Gesture) in `gestureObject/gestureObject` pairs.  
- `rootlayer`  
Stores reference to root [`layer`](https://github.com/raidho36/love-multitouch/wiki/Layer). Can not function without one.  
- `rootgesture`  
Stores reference to currently active fullscreen [`gesture`](https://github.com/raidho36/love-multitouch/wiki/Gesture), if any, `nil` otherwise.  
- `callbacks`  
Stores reference to [`callbacks`](https://github.com/raidho36/love-multitouch/wiki/Callbacks) object. Can not function without one.  

## Events:
Event handler callback is called as following: `callback ( event, source, object )`.  
`event` is event name. `source` is origin of event, i.e. `multitouch` object. `object` is the entity that triggered the event, i.e. `touch` or `gesture` object.  
Following event handler functions can be registered to `callbacks` object:  
- `maxtouches`: `id, x, y, dx, dy, pressure`   
Triggered on touch press when `maxTouches` parameter is exceeded. Touch is not processed.  
- `touchpressed`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered on `touch` press.  
- `touchreleased`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered on `touch` release. Touch object data will only remain valid during event.  
- `touchmoved`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered on `touch` move. If `forceUpdate` is set, this will be triggered every update cycle. If `dropMoved` is set, this will only trigger once every update cycle.  
- `touchheld`: [`touch`](https://github.com/raidho36/love-multitouch/wiki/Touch)  
Triggered when `touch` has been held down for `holdTime` seconds.  
- `gesturestart`: [`gesture`](https://github.com/raidho36/love-multitouch/wiki/Gesture)  
Triggered when second touch is pressed while the first one have not yet been released.  
- `gesturestop`: [`gesture`](https://github.com/raidho36/love-multitouch/wiki/Gesture)  
Triggered when either of two touches attached to the `gesture` is released. This is not triggered when touch leaves the group area to which it originally belonged. Gesture object data will only remain valid during event.  
- `gestureupdate`: [`gesture`](https://github.com/raidho36/love-multitouch/wiki/Gesture)  
Triggered when either of two touches attached to the `gesture` have been updated.  
