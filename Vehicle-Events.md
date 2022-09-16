# onVehicleUpdate
**Description:**
This event is called when the vehicle has update change.

**Parameters:**
```lua
onVehicleUpdate(Vehicle vehicle, int updateType)
```

**Example:**
```lua
function onVehicleUpdate(vehicle, updateType)
    -- Detect health change
    if(updateType == 4) then
        Player.msgAll("Vehicle " .. vehicle:getID() .. " has a new health change: " .. vehicle.health .. "%")
    end
end
```
* vehicle: The updated vehicle.
* [updateType](https://github.com/DizzasTeR/VCMP-Lua/wiki/General-Constants#vehicleupdate): The type of the update.
***
# onVehicleExplode
**Description:**
This event is called when a vehicle explodes.

**Parameters:**
```lua
onVehicleExplode(Vehicle vehicle)
```

**Example:**
```lua
function onVehicleExplode(vehicle)
    local districtName = Map.getDistrictName(vehicle.position)
    Player.msgAll("Vehicle " .. vehicle:getID() .. " exploded in " .. districtName  .. ".")
end
```
* vehicle: The exploded vehicle.
***
# onVehicleRespawn
**Description:**
This event is called when a vehicle respawns.

**Parameters:**
```lua
onVehicleRespawn(Vehicle vehicle)
```

**Example:**
```lua
function onVehicleRespawn(vehicle)
    local districtName = Map.getDistrictName(vehicle.position)
    Player.msgAll("Vehicle " .. vehicle:getID() .. " has respawned in " .. districtName  .. ".")
end
```
* vehicle: The vehicle that respawned.
***
# onPlayerRequestEnterVehicle
**Description:**
This event is called when a player tries to enter a vehicle.

**Parameters:**
```lua
onPlayerRequestEnterVehicle(Player player, Vehicle vehicle, int seat)
```

**Example:**
```lua
function onPlayerRequestEnterVehicle(player, vehicle, seat)
    if(seat > 0) then
        player:msg("You are trying to get into this car as a " .. (seat > 0 and "passenger" or "driver") .. ".")
    end
    return 1
end
```

* player: The player who is trying to use the vehicle.
* vehicle: The vehicle requested by the player.
* seat: The car seat the player is trying to sit in. (0 for driver, 1 or higher for passengers)
***
# onPlayerEnterVehicle
**Description:**
Event called when a player enters a vehicle.

**Parameters:**
```lua
onPlayerEnterVehicle(Player player, Vehicle vehicle, int seat)
```

**Example:**
```lua
function onPlayerEnterVehicle(player, vehicle, seat)
    player:msg("You have entered the vehicle and are in seat " .. seat .. " (Status: " .. (seat > 0 and "Passenger" or "Driver") .. ").")
end
```

* player: The player who entered the vehicle.
* vehicle: The vehicle used by the player.
* seat: The car seat the player is trying to sit in. (0 for driver, 1 or higher for passengers)
***
# onPlayerExitVehicle
**Description:**
Event called when a player leaves a vehicle.

**Parameters:**
```lua
onPlayerExitVehicle(Player player, Vehicle vehicle)
```

**Example:**
```lua
function onPlayerExitVehicle(player, vehicle)
    player:msg("You exited vehicle " .. vehicle:getID() .. ".")
end
```

* player: The player who exited the vehicle.
* vehicle: The vehicle that was abandoned by the player.
***