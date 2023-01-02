## onPlayerConnect
This event is triggered when a player attempts to connect to the server.
***

### Parameters
```lua
Player player
```

* **player**: the player that is connecting

***

### Example
This example send message to player.

```lua
Event.bind("onPlayerConnect", function(player)
    local playerName = player.name
    player:msg("Welcome to the server " .. playerName .. "!")
end)
```