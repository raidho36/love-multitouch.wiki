# `Callbacks` class.  
Handled internally. May be imported by `require ( "multitouch.callbacks" )`  
Used for handling callback functionality.  

## Methods:  
- `.new ( )`  
Creates a new callbacks handler object.  
Returns: new `callbacks` object.  
- `:add ( event, callback )`  
Adds `callback` function to specified `event`.  
Returns: nothing.  
- `:remove ( event, callback )`  
Removes `callback` function from specified `event`.  
Returns: nothing.
- `:clear ( [event] )`  
Removes all callbacks for all events. Optionally, will only remove callbacks for specified `event`.  
Returns: nothing.  
- `:run ( event, ... )`  
Runs all callbacks associated with event, passing all arguments to callback function. Call order is not defined.  
