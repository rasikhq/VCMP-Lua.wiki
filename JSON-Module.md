# JSON Module

## Static Functions
* _json string_ JSON.stringify(object luaData)
* _lua object_ JSON.parse(json\_string data)

## General Example
```lua
local tbl = {
    some = "wacky table",
    [1] = "parsed as json"
}

local str = JSON.stringify(tbl)
local parse = JSON.parse(str)

iprint("json.stringify", str)
iprint("json.parse", parse)
```