## Methods

**mongo.Connection.New()** - Returns a new Connection object, or nil and an error.
* auto_reconnect: (default = false) - attempt to reconnect if the database connection is lost
* rw_timeout: (default = 0, only supported in mongo >= v1.5) - tcp timeout in seconds - this is for read/write, not connect.

    db,err = mongo.Connection.New([{[auto_reconnect], [rw_timeout]}])


**connect** - Connect to a mongod instance, optionally specifying a port
* connection_str:  the database to which you want to connect - [hostname][:port number]  e.g. "localhost:27018"

    ok,err = db:connect(connection_str)

**auth** - Authorize access to a particular database.  Authentication is separate for each database on the server -- you may authenticate for any number of databases on a single connection. The "admin" database is special and once authenticated provides access to all databases on the server.

* dbname:  database to authenticate (required)
* username:  username to authenticate against (required)
* password:  password to authenticate against (required)
* digestPassword:  if password is _plain text_, set this to true. otherwise assumed to be pre-digested


    `ok,err = db:auth({dbname=[database name],`
                      username=[user name], 
                      password=[password] 
                      [,digestPassword=[true | false]]})



**count** - count number of objects in collection described by _namespace_
* namespace - the database name and collection e.g. mydatabase.collection_name

    count,err = db:count(namespace)

**insert(namespace, value)** - inserts a document into a given collection
* namespace - the database name and collection e.g. mydatabase.collection_name
* value - a Lua table OR JSON string describing the document to insert

    ok,err = db:insert(namespace, value)

**insert_batch** - insert multiple documents into a given collection in one call
* value_n_ - a Lua table OR JSON string describing the documents to insert

    ok,err = db:insert_batch(namespace, {value1, value2, ...})


**query** - query a given database's collection
* namespace - the database name and collection e.g. mydatabase.collection_name
* query - a Lua table OR JSON string describing the query to execute

    cursor,err = db:query(namespace, query)

**remove** - remove documents in _namespace_ matching _query_
* namespace - the database name and collection e.g. mydatabase.collection_name
* query - a Lua table OR JSON string describing the query to execute
* justOne - bool: remove only the first document found matching _query_

    ok,err = db:remove(namespace, query, justOne)



**update** - update a document in _namespace_ matching _query_
* namespace - the database name and collection e.g. mydatabase.collection_name
* query - a Lua table OR JSON string describing the query to execute

    ok,err = db:update(namespace, query, modifier, upsert, multi)



**is_failed**
    is_failed = db:is_failed()

**get_server_address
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