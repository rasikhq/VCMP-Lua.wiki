# CPR Module

## Static Functions
* _Table_ Remote.fetch(_[function handler, ]_ string url, table params, table authentication)
 
**Note: If you provide a handler function, ASYNC mode is used. The function gets called with the response when it completes**

* _Table_ Remote.post(_[function handler, ]_ string url, table options)
* * _options_:  
    {   
    &emsp;params = {key1 = _value1_, key2 = _value2_, ...},   
    &emsp;header = {key1 = _value1_, key2 = _value2_, ...},   
    &emsp;body = "",    
    &emsp;payload = {key1 = _value1_, key2 = _value2_, ...}   
}  
***(You can skip specific values by just not providing them in your table)***    

**Note: If you provide a handler function, ASYNC mode is used. The function gets called with the response when it completes**

* _Bool_ Remote.setSSLCerts(string PEMFile) — Set certification PEM info to use HTTPS URLs, always returns true

## General Example
```lua
local response = Remote.fetch("http://postman-echo.com/get?foo1=bar1&foo2=bar2", {}, {})
-- Handler function not provided, the script hangs and waits for the above call to get a response
iprint(response)

function test(result)
    iprint(result)
end

Remote.post(test, "http://www.httpbin.org/post",
                {
                    payload = {myKey = "my Value"},
                    body = "RAW body test"
                })
```