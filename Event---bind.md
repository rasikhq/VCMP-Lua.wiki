# Event Manager
## bind
Binds a function handler to an event.

```cpp
bool Event.bind(string eventName, function handler)
```

### Parameters
* _string_ eventName - The event to trigger
* _function_ handler - The function that will be called when the event is triggered

### Returns
_bool_ - **true** if the event was successfully bound, **false** if something went wrong.

### Example
```lua
function myOnServerStart()
    Logger.info("Server started!")
end
Event.bind("onServerInit", myOnServerStart) -- bind a handler

Event.bind("onServerInit", function() -- bind an anonymous function
    Logger.info("The server init event was triggered!")
end)
```