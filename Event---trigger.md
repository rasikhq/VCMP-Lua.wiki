# Event Manager
## trigger
Triggers an event, custom or not.

```cpp
bool Event.trigger(string eventName [, ...optionalArguments])
```

### Parameters
* _string_ eventName - The event to trigger

### Returns
_bool_ - **true** if the event was successfully triggered, **false** if something went wrong.

### Example
```lua
Event.create("myEvent")
Event.bind("myEvent", function(...)
    Logger.info("myEvent!")
end)

Event.bind("onServerInit", function()
    Event.trigger("myEvent") -- trigger my custom event
end)
```