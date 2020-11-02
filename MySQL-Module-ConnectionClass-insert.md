# MySQL Connection
## insert
Performs an insertion query and returns the last inserted row id
```cpp
int MySQLConnection:insert(string query [, ...optionalParameters])
int MySQLConnection:insert(function callback, string query [, ...optionalParameters])
```

### Parameters
* _string_ function — Function to call with the last row id **(OPTIONAL)**
* _string_ query — The query to execute
* _optional_ optionalParameters — Forward any extra parameters with the query (Used for prepared statements)

### Returns
_int_ - Last row id or false if something went wrong

### Example
```lua
if MySQLTests.insert then
    local row_id = connection:insert("INSERT INTO test_table (name) VALUES (?)", {"omaigawd2"})
    if row_id ~= false then
        print("Received row id: "..tostring(row_id))
    end
end
```