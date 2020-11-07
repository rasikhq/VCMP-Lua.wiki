# Server Functions
***
## Server Class

### Functions
* [getSettings()](https://github.com/DizzasTeR/VCMP-Lua/wiki/Server-Functions-getSettings)

* getOption(ServerOption option) — Gets value of a server option
* setOption(ServerOption option, bool toggle) — Toggles a server option

* getName() — _string_ Server Name
* setName(string newServerName)

* getPassword() — _string_ Server Password
* setPassword(string newServerPassword)

* setClassPosition:
    * setClassPosition(Table position)
    * setClassPosition(float x, float y, float z)

* setClassCameraPosition:
    * setClassCameraPosition(Table position)
    * setClassCameraPosition(float x, float y, float z)

* setClassCameraLook:
    * setClassCameraLook(Table position)
    * setClassCameraLook(float x, float y, float z)

* [getBounds()](https://github.com/DizzasTeR/VCMP-Lua/wiki/Server-Functions-getBounds)
* setBounds(float max_X, float min_X, float max_Y, float min_Y)

* getSkinID(string skinName)
* getSkinName(int skinID)

* getWeaponID(string weaponName)
* getWeaponName(int weaponID)

* getDistrictName:
    * getDistrictName(Table position)
    * getDistrictName(float x, float y, float z)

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
* vehicleRespawnHeight