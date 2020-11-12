# MySQL Connection
## execute
Executes a mysql query and returns the number of affected rows
```cpp
int MySQLConnection:execute(string query [, ...optionalParameters])
int MySQLConnection:execute(function callback, string query [, ...optionalParameters])
```

### Parameters
* _string_ function — Function to call with the number of affected rows **(OPTIONAL)**
* _string_ query — The query to execute
* _optional_ optionalParameters — Forward any extra parameters with the query (Used for prepared statements)

### Returns
_int_ - Number of affected rows if successful, false if the query failed

### Example #1
```lua
local result = connection:execute("UPDATE test_table SET name = ? WHERE id = ?", {"dizzo", 1})
if result ~= false then
    print("Affected rows execution result 1: "..tostring(result))

    result = connection:execute("UPDATE test_table SET name = ? WHERE id = ?", {[2] = 2, [1] = "epic"})
    print("Affected rows execution result 2: "..tostring(result))

    -- Simple statement (Works for query and insert as well)
    result = connection:execute("UPDATE test_table SET name = 'topkek' WHERE id = 2")
    print("Affected rows execution result 3: "..tostring(result))
end
```

### Example #2
```lua
-- callback versions
connection:execute(function(result)
    print("OK")
end, "UPDATE test_table SET score = 100 WHERE name LIKE ?", {"%dizz%"})
```