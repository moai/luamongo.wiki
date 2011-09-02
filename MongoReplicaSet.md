## Methods

**mongo.ReplicaSet.New(auto_reconnect, rw_timeout)** - Returns a new Connection object, or nil and an error.

    db,err = mongo.ReplicaSet.New(name, {hostAndPort1, ...})

* name: (string) - the name of the mongodb replica set to which you want to connect
* hostAndPort: (table) - a table of strings containing the host and port of the servers in your replica set

---

The remaining methods are identical to those found in <a href="https://github.com/moai/luamongo/wiki/MongoConnection">MongoConnection</a>.