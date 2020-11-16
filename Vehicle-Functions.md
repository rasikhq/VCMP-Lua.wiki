# Vehicle
***
## Class Static Functions

* Vehicle.type() — Returns entity type (string "Vehicle")
* Vehicle.findByID(int id) — Returns a Vehicle with the matching id, nil otherwise
* Vehicle.count() — Returns the total number of Vehicle instances right now (Vehicle count)
* Vehicle.getActive() — Returns a table of all vehicles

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
* streamedForPlayer(Player player) — Is the vehicle streamed for player or not (bool)
* getOption(VehicleOption option) — Return the state of a vehicle option
* setOption(VehicleOption option, bool status) — Set the state of a vehicle option
* getSpeed([VehicleSpeed speedType]) — Returns a table with speed {x, y, z}
* setSpeed:
    * setSpeed([VehicleSpeed speedType = VehicleSpeed.normal], float x, float y, float z, bool addSpeed)
    * setSpeed([VehicleSpeed speedType = VehicleSpeed.normal], table speedValues, bool addSpeed)
* getRotation() — Returns a table: { euler = {x, y, z}, quaternion = {x, y, z, w} }
* setRotation:
    * setRotation(Table rotation) — If the table can be 3 values (Euler) or 4 values (Quaternion)
    * setRotation(float x, float y, float z [, float w])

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