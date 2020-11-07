## getInfo
Returns blip information
```cpp
Table Blip.getInfo(int blipID)
```

### Parameters
* _blipID_ The blip ID to get information of

### Returns
_Table_ - A table with following:
```
{
["world"]      = INT
["position"]   = TABLE{x, y, z}
["scale"]      = INT
["color"]      = INT
["sprite"]     = INT
}
```

### Example
```lua
Event.bind("onServerInit", function()
    local myBlip = Blip.create(1, {0, 0, 0}, 1, 0xFFFFFF, 16)
    local blipInfo = Blip.getInfo(myBlip)
    iprint(blipInfo)
end)
```