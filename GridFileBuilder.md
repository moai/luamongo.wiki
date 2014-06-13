##Methods
**mongo.GridFileBuilder.New(connection, dbname, chunksize, prefix)**

    builder, err = mongo.GridFS.New([connection obj], [dbname][, chunksize [, prefix]])

---

**builder:append(string)**

    ok, err = builder:append([string])

---

**builder:write(string)**

    ok, err = builder:write([string])

It is an alias of `builder:append(string)`.

---

**builder:build(remote_filename)**

    ok, err = gridfs:build([remote_filename])

---

###Example

    local mongo = require('mongo')

    -- Create a connection object
    local db = assert(mongo.Connection.New())

    -- connect to the server on localhost
    assert(db:connect('localhost'))

    -- create a GridFileBuilder handle
    local builder = assert(mongo.GridFileBuilder.New(db, 'test'))

    -- example loop generating data on-the-fly
    for i=1,100 do
        assert(builder:append(string.format("Line number %d\n", i)))
    end

    -- set the name of the file and it will be visible in GridFS
    assert(builder:build('myfile.txt'))

    -- create a GridFS handle
    local gridfs = assert(mongo.GridFS.New(db, 'test'))

    local gridfile = assert(gridfs:find_file('myfile.txt'))

    -- print file content
    for i=1,gridfile:num_chunks() do
        local chunk = assert(gridfile:chunk(i-1))
        io.write(chunk:data())
    end
