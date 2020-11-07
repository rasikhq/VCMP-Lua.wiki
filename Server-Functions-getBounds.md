## getBounds
Returns map boundaries
```cpp
Table Server.getBounds()
```

### Parameters
* None

### Returns
_Table_ - A table with following:
```
{
["max_X"]    = FLOAT
["min_X"]    = FLOAT
["max_Y"]    = FLOAT
["min_Y"]    = FLOAT
}
```

### Example
```lua
Event.bind("onServerInit", function()
    local bounds = Server.getBounds()
    print(bounds.max_X)
end)
```