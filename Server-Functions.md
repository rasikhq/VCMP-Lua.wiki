# Server Functions
***
## Server Class

## Static Functions
### Settings
* [getSettings()](https://github.com/DizzasTeR/VCMP-Lua/wiki/Server-Functions-getSettings)

* getMaxPlayers()
* setMaxPlayers()

* getOption([ServerOption](https://github.com/DizzasTeR/VCMP-Lua/wiki/General-Constants) option) — Gets value of a server option
* setOption([ServerOption](https://github.com/DizzasTeR/VCMP-Lua/wiki/General-Constants) option, bool toggle) — Toggles a server option

* getName() — _string_ Server Name
* setName(string newServerName)

* getPassword() — _string_ Server Password
* setPassword(string newServerPassword)

### Class Selection Settings
* setClassPosition:
    * setClassPosition(Table position)
    * setClassPosition(float x, float y, float z)

* setClassCameraPosition:
    * setClassCameraPosition(Table position)
    * setClassCameraPosition(float x, float y, float z)

* setClassCameraLook:
    * setClassCameraLook(Table position)
    * setClassCameraLook(float x, float y, float z)

### Administrative
* banIP(string ip)
* unbanIP(string ip)
* isIPBanned(string ip)

### Skin
* getSkinID(string skinName)
* getSkinName(int skinID)

### Explosion
* createExplosion(int world, int type, table position, Player/nil creator, bool grounded)
***

## Properties
* tick
* fallTimer
* timeRate
* hour
* minute
* weather
* gravity
* waterLevel
* gameSpeed
* flightAltitude
* maxPlayers
* vehicleRespawnHeight
* wastedSettings
```lua
WastedSettings table:
{
    ["deathTimer"] = number,
    ["fadeTimer"] = number,
    ["fadeInSpeed"] = float,
    ["fadeOutSpeed"] = float,
    ["fadeColour"] = number,
    ["corpseFadeStart"] = number,
    ["corpseFadeTime"] = number
}
```
* killDelay