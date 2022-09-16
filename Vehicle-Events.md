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

* [onPlayerRequestEnterVehicle(Player player, Vehicle vehicle, int seat)](https://github.com/DizzasTeR/VCMP-Lua/wiki/Player-Events-onPlayerRequestEnterVehicle)
* [onPlayerEnterVehicle(Player player, Vehicle vehicle, int seat)](https://github.com/DizzasTeR/VCMP-Lua/wiki/Player-Events-onPlayerEnterVehicle)
* [onPlayerExitVehicle(Player player, Vehicle vehicle)](https://github.com/DizzasTeR/VCMP-Lua/wiki/Player-Events-onPlayerExitVehicle)