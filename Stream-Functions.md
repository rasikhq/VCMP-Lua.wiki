# Stream
***
## Class Static Functions
* None

## Methods

* readByte() — Read data as bytes
* readNumber() — Read data as integers/numbers
* readFloat() — Read data as decimal/number
* readString() — Read data as text

* writeBtye(uint8_t data) — Write bytes into data stream
* writeNumber(int data) — Write integer/number into data stream
* writeFloat(float data) — Write a decimal into data stream
* writeString(string data) — Write text into data stream

* send(Player player / nil) — Send the stream to the player or all players if player is nil
* clear() — Clear all the data stream

### Read-Only Methods
* None

### Properties
* None

### General Example

```lua
local player = Player.findByID(0)
if player then
    player.health = 200
    player:msg("Your health is now: "..player.health.."%")
else
    Logger.warn("Player with id 0 not found. Total players in-game: "..Player.count())
end
```