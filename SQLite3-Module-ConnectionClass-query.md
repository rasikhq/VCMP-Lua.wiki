# SQLiteDatabase
## exec
Executes a sqlite query
```cpp
int SQLiteDatabase:query(string query [, ...optionalParameters])
```

### Parameters
* _string_ query — The query to execute
* _optional_ optionalParameters — Forward any extra parameters with the query (Used for prepared statements)

### Returns
_int_ - Return code

### Example
* Please check out the [General SQLite Example](https://github.come/DizzasTeR/VCMP-Lua/wiki/SQLite3-Module-ConnectionClass-exec)