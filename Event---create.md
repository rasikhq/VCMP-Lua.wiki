# Event Manager
## create
Creates and registers a custom event/signal that can be triggered and bound to.
```cpp
bool Event.create(string eventName)
```

### Parameters
* _string_ eventName - Name the custom event

### Returns
_bool_ - **true** if the event was successfully created, **false** if something went wrong.

### Example
```lua
local eventCreated = Event.create("myEvent")
if eventCreated then
    Event.bind("myEvent", function(...)
        Logger.info("myEvent!")
    end)
    Event.trigger("myEvent")
    -- myEvent! is logged
end
```