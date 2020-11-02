# MySQL.createConnection
## createConnection
Establish a MySQL connection with a **MySQLAccount** instance
```cpp
MySQLConnection MySQL.createConnection(MySQLAccount account)
```

### Parameters
* _MySQLAccount_ account - The account to use

### Returns
_MySQLConnection_ - Returns an instance of MySQLConnection if successful otherwise an exception is thrown if the account is invalid

### Example
```lua
local account = MySQL.createAccount("127.0.0.1", "myuser", "mypass", "mydatabase")
local connection = MySQL.createConnection(account)
```