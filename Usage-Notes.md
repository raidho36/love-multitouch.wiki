# Usage notes

- some functions that require `group` argument can accept `group` object or its `.id`; objects don't keep `group` reference, instead they store its `.id` number  
- shapes can be created with `nil` group, making them clip through whole layer  
- all shapes belonging to the same group treated as solid contiguos object, even if they are disjoint or even span several (possibly nested) layers  
- callbacks are called with arguments: `callback name`, `source`, `object`  
- when second tap is landed while the last one is still held, a gesture is generated; it will not reset until either of those touches are released  
- you can configure the amount of time it takes to trigger `touchheld` event, the amount of time during which successive tap will increase `taps` count and maximum distance from last tap that will not reset `taps` count  
- touch data can be accessed directly, without using events: multitouch root object and each group object have `present[ ]` and `past[ ]` tables storing present and past touches respectively, in `id/touchObject` pairs; `count` field indicates number of live touches currently present; `gesture` field contains reference to currently active gesture, if any  
- layers can be nested with arbitrary hierarchy; transformation of parent layer applies to all of its children objects, including other layers  
- `touchenter` and `touchleave` events only generated for groups; these events do not trigger `touchpressed` and `touchreleased`, and vice versa  
- shape area borders are inclusive (makes a difference for axis aligned borders)  
- motionless touches can be forced to update, which is useful if hit test objects are moving around continuously  
- excessive touch motion update events can be dropped; their delta values are accumulated and at the next update cycle a single update event is generated  
- open polygons can be used to cover large sections of the screen; two point open polygon splits the screen in half across the line segment, etc.  
- if you modify objects' transformation directly, make sure to `:update()` it  
- if you change objects' depth directly, make sure to `:sort()` parent layer  
- library provides no way to un-`:hook()` update functions, if you plan on doing so, make sure to store original functions references somewhere  
	- alternatively, you can call update functions manually without hooking them  
- `maxtouches` event is only raised when number of active touches exceeds maximum number in `.config.maxtouches` field (5); instead of passing a touch object as 3rd argument, it passes input event data; generally useless  
- if you misspell callback name, it will be simply ignored  

