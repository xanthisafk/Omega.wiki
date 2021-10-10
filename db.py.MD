A library used to create an instance of database connection and run queries.

***

### Imports
* psycopg2
* loggers.logger

### `__init__` for `PostgreSQL` class
When called, it creates an instance of database connection. Any queries can be run through it.

args:
* self: PostgreSQL -> Instance of self class
* DB_NAME: str -> Name of databse
* DB_USER: str -> Username of connection
* DB_PASS: str -> Password of user
* DB_HOST: str -> URL of host to connect

returns:
* None

### `connect()` function
Similar to `__init__` but attemps to connect (or reconnect) to database.

args:
* self: PostgreSQL -> Instance of self class
* DB_NAME: str -> Name of databse
* DB_USER: str -> Username of connection
* DB_PASS: str -> Password of user
* DB_HOST: str -> URL of host to connect

returns:
* None

### `close()` function
Closes the connection with database

args:
* self: PostgreSQL -> Instance of self class

returns:
* None

### `commit()` function
Commits the changes to databse.

args:
* self: PostgreSQL -> Instance of self class

returns:
* None

### `execute()` function
Execute the string passed to function.

args:
* self: PostgreSQL -> Instance of self class
* string: str -> The query string to be executed

returns:
* respnse: list/tuples -> The result if any

### `fetch` function
Fetches the given string and returns the response.

args:
* self: PostgreSQL -> Instance of self class

returns:
* None

### `string_fetch()` function
Creates a string based on passed arguments and executes fetch with it.

args:
* self: PostgreSQL -> Instance of self class
* row: str -> Name of row to be searched
* table: str -> Name of table to be queried
* column: str (Optional) -> Used to attach `WHERE` clause to the query.  This is the column value
* value: str (Optional) -> Value for `WHERE` clause

returns:
* response: list/tuple -> Returns the response after executing fetch.

### `insert()` function
Creates an `INSERT` query string and executes it.

args:
* self: PostgreSQL -> Instance of self class
* table: str -> Name of table to work in
* fields: str/list -> Name of field(s) that will be inserted
* values: str/int/list -> Value(s) to be inserted
* row: str (Optional) -> Row name for `WHERE` clause
* data: str/int (Optional) -> Value of `row` for `WHERE` clause

returns:
* string: str -> Generated query string



