# Event Manager
## cancel
Cancels an event from further signaling and possibly stop its effect (if supported)

```cpp
bool Event.cancel()
```

### Parameters
* None

### Returns
_bool_ - Always returns true

### Example #1
```lua
Event.bind("onServerInit", function()
    Logger.info("First!")
    Event.cancel() -- Cancel this event from going further
end)

-- This will not be triggered now
Event.bind("onServerInit", function()
    Logger.info("Second!")
end)
```

### Example #2
```lua
Event.bind("onPlayerChat", function()
    Event.cancel() -- Chat won't be sent
end)
```