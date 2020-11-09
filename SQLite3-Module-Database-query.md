# SQLiteDatabase
## query
Executes a sqlite query
```cpp
Table SQLiteDatabase:query(string query [, ...optionalParameters])
```

### Parameters
* _string_ query — The query to execute
* _optional_ optionalParameters — Forward any extra parameters with the query (Used for prepared statements)

### Returns
_Table_ - A table with the fetched rows stored in numerical indexed order

### Example
* Please check out the [General SQLite Example](https://github.com/DizzasTeR/VCMP-Lua/wiki/SQLite3-Module-Database-exec)