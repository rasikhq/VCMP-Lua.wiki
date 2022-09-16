```lua
function onVehicleUpdate(vehicle, updateType)
    -- Detect health change
    if(updateType == 4) then
        Player.msgAll("Vehicle " .. vehicle:getID() .. " has a new health change: " .. vehicle.health .. "%")
    end
end
```
# 
* **int** [updateType](https://github.com/DizzasTeR/VCMP-Lua/wiki/General-Constants#vehicleupdate) - The type of the update