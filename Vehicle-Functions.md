# Vehicle
***
## Class Static Functions

* Vehicle.type() — Returns entity type (string "Vehicle")
* Vehicle.findByID(int id) — Returns a Vehicle with the matching id, nil otherwise
* Vehicle.count() — Returns the total number of Vehicle instances right now (Vehicle count)
* Vehicle.getActive() — Returns a table of all vehicles
* Vehicle.resetAllHandlings() — Resets all server vehicle models handling to default.
* Vehicle.modelHandlingRuleExists(int model, int rule) — Checks if a rule exists on model, returns a numeric that you can cast to boolean
* Vehicle.resetModelHandlingRule(int model, int rule) — Reset handling rule for a specific vehicle model.
* Vehicle.resetModelHandlingRules(int model) — Reset handling rules for a specified vehicle model.
* Vehicle.getModelHandlingRule(int model, int rule) — Get handling data of specific vehicle model. Returns a float value.
* Vehicle.setModelHandlingRule(int model, int rule, float value) — Set handling rule for a specific vehicle model!

## Constructor(s)
```cpp
Vehicle:new(int model, int world, float x, float y, float z [, int primaryColor, int secondaryColor])
Vehicle:new(int model, int world, table positionAndAngle [, int primaryColor, int secondaryColor])
```

### Read-Only Methods

* getType() — Same as static type
* getID() — Return vehicle's ID
* getModel() - Return vehicle's Model

## Methods

* destroy() — Destroys and deletes the vehicle
* respawn() — This function will instantly respawn the specified vehicle instance
* repair() / fix()  — This function will fix the vehicle.
* streamedForPlayer(Player player) — Is the vehicle streamed for player or not (bool)
* getOption([VehicleOption](https://github.com/DizzasTeR/VCMP-Lua/wiki/Vehicle-Constants#vehicleoption) option) — Return the state of a vehicle option
* setOption([VehicleOption](https://github.com/DizzasTeR/VCMP-Lua/wiki/Vehicle-Constants#vehicleoption) option, bool status) — Set the state of a vehicle option
* getSpeed([VehicleSpeed speedType]) — Returns a table with speed {x, y, z}
* setSpeed:
    * setSpeed([VehicleSpeed speedType = VehicleSpeed.normal], float x, float y, float z, bool addSpeed)
    * setSpeed([VehicleSpeed speedType = VehicleSpeed.normal], table speedValues, bool addSpeed)
* getRotation() — Returns a table: { euler = {x, y, z}, quaternion = {x, y, z, w} }
* setRotation:
    * setRotation(Table rotation) — If the table can be 3 values (Euler) or 4 values (Quaternion)
    * setRotation(float x, float y, float z [, float w])
* getPartStatus(part) — returns status for part
* setPartStatus(part, status)
* getTyreStatus(part) — returns status for part
* setTyreStatus(part, status)
* resetHandling() — Reset all handling rules
* resetHandlingRule(int rule / table rulesToReset) — Reset handling rule/data
* hasHandlingRule(int rule) — Boolean indicating if a handling rule on a vehicle instance was changed or not
* getHandlingRule(int rule) — Get handling rule of vehicle. Returns a float value
* setHandlingRule(int rule, float value) — Set handling rule to vehicle
* getOccupant(seat) — The value passed to it is the slot number. 0 for driver, 1-8 for passengers.
* getTurretRotation() — returns float, float (horizontal, vertical) rotations
* set3DArrowToPlayer(Player otherPlayer, bool state) — Makes a 3d arrow appear on top of the vehicle to player
* get3DArrowToPlayer(Player otherPlayer) — Return if 3D arrow is current in that player


### Properties

* data — Table
* position — Table
* angle/rotation — Table { euler = {x, y, z}, quaternion = {x, y, z, w} }
* world — int
* health — int
* idleRespawnTime — int
* spawnPosition — Table
* spawnRotation — Table
* color — Table - {primaryColor, secondaryColor}
* radio — int
* damage — int
* immunity — int
* taxiLight — bool

### Handling
* 1 Mass
* 2 DimensionsX
* 3 DimensionsY
* 4 DimensionsZ
* 5 CentreOfMassX
* 6 CentreOfMassY
* 7 CentreOfMassZ
* 8 PercentSubmerged
* 9 TractionMultiplier
* 10 TractionLoss
* 11 TractionBias
* 12 NumberOfGears
* 13 MaxSpeed
* 14 Acceleration
* 15 DriveType
* 16 EngineType
* 17 BrakeDeceleration
* 18 BrakeBias
* 19 SteeringLock
* 20 SuspensionForceLevel
* 21 SuspensionDampening
* 22 SeatOffset
* 23 DamageMultiplier
* 24 SuspensionUpperLimit
* 25 SuspensionLowerLimit
* 26 SuspensionBias
* 27 SuspensionAntiDive
* 28 Flags
* 29 LightsFront
* 30 LightsRear
* 31 SuperiorGrip
* 32 FlyingMode
* 33 DriveOnWater

### General Example

```lua
local entity = Vehicle.findByID(1)
if entity then
    entity.world = 2
    Logger.info("Model of entity: "..entity:getModel())
else
    Logger.warn("No entity with id 1 found. Total entities in-game: "..Vehicle.count())
end
```