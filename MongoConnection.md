**Methods**

    db,err = mongo.Connection.New(t)
Returns a new Connection object, or nil and an error. Accepts an optional table of features:
* auto_reconnect, (default = false)
* rw_timeout, (default = 0, only supported in mongo >= v1.5)

    ok,err = db:connect(connection_str)
Connects to the database described by connection_str.  e.g. localhost, localhost:27018, localhost/[database name]

    ok,err = db:auth(t)
Authenticates a given database using a table of parameters:

* dbname, database to authenticate (required)
* username, username to authenticate against (required)
* password, password to authenticate against (required)
* digestPassword, set to true if password is pre-digested (default = true)
count,err = db:count(namespace)
ok,err = db:insert(namespace, value)
ok,err = db:insert(namespace, {value1, value2, ...})
Inserts multiple documents in one system call.

cursor,err = db:query(namespace, query)
TODO: document more options

ok,err = db:remove(namespace, query, single)
ok,err = db:update(namespace, query, modifier, upsert, multi)
is_failed = db:is_failed()
addr = db:get_server_address()

    require('mongo')

    -- Create a connection object
    local db = assert(mongo.Connection.New())

    -- connect to the server on localhost
    assert(db:connect('localhost'))

    -- insert a value into the namespace 'test.values'
    assert(db:insert('test.values', {a = 10, b = 'str1'}))

    -- the same using a JSON string
    assert(db:insert('test.values', "{'a': 20, 'b': 'str2'}"))

    -- insert a multiple values into the namespace 'test.values'
    assert(db:insert_batch('test.values', {{a = 10, b = 'str1'}, {c = 11, d = 'str2'}}))

    -- print the number of rows in the namespace 'test.values'
    print(db:count('test.values'))

    -- query all the values in the namespace 'test.values'
    local q = assert(db:query('test.values', {}))

    -- loop through the result set
    for result in q:results() do
            print(result.a)
            print(result.b)
    end