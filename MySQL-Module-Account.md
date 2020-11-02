# MySQL.createAccount
## createAccount
Creates a MySQL account with the given details and returns a **MySQLAccount** instance
```cpp
MySQLAccount MySQL.createAccount(string host, string user, string password, string database [, int port = 3306, string unix_socket = ""])
```

### Parameters
* _string_ host - The host to connect to
* _string_ user - Account username to use
* _string_ password - The password to authorize the account
* _string_ database - The database to request
* _int_ port - The port to use. _Default: 3306_
* _string_ unix_socket - The unix socket to use **(Only for Linux)** _(Default empty string)_

### Returns
_MySQLAccount_ - Returns an instance of MySQLAccount if successful

### Example
```lua
local account = MySQL.createAccount("127.0.0.1", "myuser", "mypass", "mydatabase")
```