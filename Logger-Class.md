# Logger

A simple class that provides functionality to log information

## Static Class Methods
* setLevel(int level) — 0: Debug level | 1: Info level | 2: Warn level | 3: Error level | 4: Critical level
* debug(string message)
* info(string message)
* warn(string message)
* error(string message)
* critical(string message)

## Example
```lua
Logger.info("An info log")
Logger.warn("A warning log")
Logger.error("An error log")

Logger.setLevel(2)
Logger.error("This error log won't be displayed but will be logged in the logfile if specified")
```