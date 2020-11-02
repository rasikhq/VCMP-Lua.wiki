# MySQL Connection
## query
Executes a mysql query and returns the result as a table
```cpp
int MySQLConnection:query(string query [, ...optionalParameters])
int MySQLConnection:query(function callback, string query [, ...optionalParameters])
```

### Parameters
* _string_ function — Function to call with the number of affected rows **(OPTIONAL)**
* _string_ query — The query to execute
* _optional_ optionalParameters — Forward any extra parameters with the query (Used for prepared statements)

### Returns
_table_ - Query result. May be an empty table if no matching results. nil if the query failed

### Example
```lua
if MySQLTests.query then
        local result = connection:query("SELECT * FROM test_table WHERE name = ?", {"dizzo"})
        print("Got #"..#result.." results")
        if #result > 0 then
            local row = result[1]
            print("["..type(row.id).."] "..row.id.." => ["..type(row.name).."] "..row.name)
        end
    end
```