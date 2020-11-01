# Event Manager
## unbind
Un-Binds a function handler from an event.

```cpp
bool Event.unbind(string eventName, function handler)
```

### Parameters
* _string_ eventName - The event to trigger
* _function_ handler - The function handler to remove

***
**NOTE:** Anonymous handlers cannot be unbound
***

### Returns
_bool_ - **true** if the event was successfully unbound, **false** if something went wrong.

### Example
```lua
function myOnServerStart()
    Logger.info("Server started!")
end

Event.bind("onServerInit", myOnServerStart) -- bind a handler

-- Lets remove it now
Event.unbind("onServerInit", myOnServerStart)

Event.bind("onServerInit", function() -- bind an anonymous function
    Logger.info("The server init event was triggered!")
end)
```