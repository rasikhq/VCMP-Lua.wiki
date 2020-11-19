# CPR Module

## Static Functions
* _Table_ Remote.fetch(string url, table params, table authentication) — **Works for HTTP URLS**

## General Example
```lua
local response = Remote.fetch("http://postman-echo.com/get?foo1=bar1&foo2=bar2", {}, {})
iprint(response)
```