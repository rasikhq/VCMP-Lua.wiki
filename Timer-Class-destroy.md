## destroy
Destroys a timer
```cpp
Timer Timer.destroy(Timer timer)
```

### Parameters
* _Timer_ timer — The timer to destroy

### Returns
* Nothing

### Example
```lua
Timer.create(function(myNum, myMsg)
    Logger.info("["..myNum.."] -> "..myMsg)
    Timer.destroy(thisTimer) -- thisTimer is a hidden var which refers to the currently executed timer
end, 1000, 3, 100, "My Message")
```