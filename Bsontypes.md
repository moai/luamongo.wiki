luamongo automatically marshals data between
[Lua types](http://www.lua.org/manual/5.1/manual.html#2.2) and
[BSON types](http://www.mongodb.org/display/DOCS/BSON). Here is the mapping:

<table>
<th>Lua Type</th><th>BSON Type</th><th>Notes</th>
<tbody>
<tr><td>nil</td><td>Null</td><td>value</td></tr>
<tr><td>boolean</td><td>Boolean</td><td></td></tr>
<tr><td>number</td><td>Floating point</td><td>	</td></tr>
<tr><td>string</td><td>String</td><td>	</td></tr>
<tr><td>table</td><td>new BSON Document by iterating pairs</td><td></td></tr>
<tr><td>mongo.Date</td><td>UTC Datetime</td><td>milliseconds since epoch, 64-bit, precision lost</td></tr>
<tr><td>mongo.Timestamp</td><td>Timestamp</td><td>special mongodb type, 64-bit, precision lost</td></tr>
<tr><td>mongo.RegEx</td><td>Regular Expression</td><td></td></tr>	
<tr><td>mongo.NumberInt</td><td>32-bit integer</td><td></td></tr>	
<tr><td>mongo.NumberLong</td><td>64-bit integer</td><td>precision lost</td></tr>
<tr><td>mongo.Symbol</td><td>Symbol</td><td></td></tr>	
<tr><td>mongo.ObjectId</td><td>ObjectID</td><td><a href="http://www.mongodb.org/display/DOCS/Object+IDs">MongoDB document ID</a></td></tr>
<tr><td>thread</td><td>UNSUPPORTED</td><td></td></tr>	
<tr><td>function</td><td>UNSUPPORTED</td><td></td></tr>	
<tr><td>userdata</td><td>UNSUPPORTED</td><td></td></tr>
<tbody>
</table>
	
###How To Use BSON Types
You use the non-native types as follows:

store 'foo' as an integer, and 'bar' as a float

    db:insert('test.values', { foo = mongo.NumberInt(5), bar = 5 }

###64-bit Integer Precision Warning

Many BSON types are natively 64-bit integers. However, Lua numbers only support
52-bits of integer precision. Thus, if you convert these BSON types into Lua,
you may lose precision.

###Implementation Notes

The various BSON type objects (e.g. mongo.Date) work by creating a table with
the following structure:

    t[1] = value

    getmetatable(t).__bsontype = numeric_code_of_bson_type

When the marshalling code sees a table with this metatable field, it will change
how it marshals the object. You can find this in
[utils.cpp [90]](https://github.com/moai/luamongo/blob/master/utils.cpp).
