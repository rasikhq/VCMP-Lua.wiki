# Event Manager
## trigger
Triggers an event, custom or not.

```cpp
bool Event.trigger(string eventName [, ...optionalParameters])
```

### Parameters
* _string_ eventName - The event to trigger
* _optional_ parameters - Any number of optional parameters that should be forwarded

### Returns
_bool_ - **true** if the event was successfully triggered, **false** if something went wrong.

### Example
```lua
Event.create("myEvent")
Event.bind("myEvent", function(myNum, ...)
    Logger.info("myEvent! Number: "..tostring(myNum))
end)

Event.bind("onServerInit", function()
    Event.trigger("myEvent", 10) -- trigger my custom event
end)
```