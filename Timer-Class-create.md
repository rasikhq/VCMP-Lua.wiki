## create
Creates a timer
```cpp
Timer Timer.create(function callback, int interval, int repeat [, ...optionalParameters])
```

### Parameters
* _function_ callback — A handler function to be called
* _int_ interval — Timer interval in miliseconds (Minimum interval allowed is 50ms)
* _int_ repeat — How many times should the timer repeat or -1 to repeat indefinitely

### Returns
_Instance_ - **Timer** instance/object if the timer was created successfully, **nil** if something went wrong.

### Example
```lua
Timer.create(function(myNun, myMsg)
    Logger.info("["..myNum.."] -> "..myMsg) 
end, 1000, 1, 100, "My Message")
```