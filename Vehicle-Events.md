# Vehicle Events

## onVehicleUpdate
**Description:**
This event is called when the vehicle has update change.

**Example:**
```lua
function onVehicleUpdate(vehicle, updateType)
    -- Detect health change
    if(updateType == 4) then
        Player.msgAll("Vehicle " .. vehicle:getID() .. " has a new health change: " .. vehicle.health .. "%")
    end
end
```
* vehicle: The vehicle that was updated.
* [updateType](https://github.com/DizzasTeR/VCMP-Lua/wiki/General-Constants#vehicleupdate): The type of the update.
***
* [onVehicleExplode(Vehicle vehicle)](https://github.com/DizzasTeR/VCMP-Lua/wiki/Vehicle-Events-onVehicleExplode)
* [onVehicleRespawn(Vehicle vehicle)](https://github.com/DizzasTeR/VCMP-Lua/wiki/Vehicle-Events-onVehicleRespawn)

* [onPlayerRequestEnterVehicle(Player player, Vehicle vehicle, int seat)](https://github.com/DizzasTeR/VCMP-Lua/wiki/Player-Events-onPlayerRequestEnterVehicle)
* [onPlayerEnterVehicle(Player player, Vehicle vehicle, int seat)](https://github.com/DizzasTeR/VCMP-Lua/wiki/Player-Events-onPlayerEnterVehicle)
* [onPlayerExitVehicle(Player player, Vehicle vehicle)](https://github.com/DizzasTeR/VCMP-Lua/wiki/Player-Events-onPlayerExitVehicle)