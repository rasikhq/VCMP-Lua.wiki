## getSettings
Returns server's settings
```cpp
Table Server.getSettings()
```

### Parameters
* None

### Returns
_Table_ - A table with following:
```
{
["maxPlayers"]          = MAX_PLAYERS(int),
["serverPassword"]      = SERVER_PASSWORD(string),
["serverName"]          = SERVER_NAME(string),
["port"]                = SERVER_PORT(int),
["flags"]               = SERVER_FLAGS(int)
}
```

### Example
```lua
Event.bind("onServerInit", function()
    iprint(Server.getSettings())
    Server.setName("Test Name")
    Server.setPassword("testpass")
    iprint(Server.getSettings())
end)
```