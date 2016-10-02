Protocol
========

Godis reuse ideas from redis protocol but it's not compatible. Godis protocol can serialize strings, integers, arrays and key-values where key and value are strings. Protocol works on top TCP.

Some commands support `async` that is server will *not* send acknowledgement back to the client if `async=1`.

TTL is in golang Duration format. Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h" according time package <https://golang.org/pkg/time/>. `2m` means key will b stored 2 minutes.

List of commands with binary format

* SET/UPDATE

Set or update new value with corresponding key.

`SET\r\n<numberOfBytes>\r\n<key>\r\n<value>\r\n<TTL in duration format>\r\n<async>\r\n`

Example to set string value `uno` with key `one` forever (`ttl=0`). More about [value](https://github.com/sayevsky/godis/wiki/Value)

`SET\r\n3\r\none\r\n@3\r\nuno\r\n0\r\n0\r\n`

Update has effect only if previous value exist.

`UPD\r\n3\r\none\r\n@3\r\nuno\r\n0\r\n0\r\n`

* GET

Get value by key

`GET\r\n<numberOfBytesOfKey>\r\n<key>\r\n`

Example to get value by key=`one`

`GET\r\n3\r\none\r\n`

* DELETE

Delete key-value by key

`DEL\r\n<numberOfBytesOfKey>\r\n<key>\r\n<async>\r\n`

Example to delete by key=`one`

`DEL\r\n3\r\none\r\n0\r\n`

* KEYS

Returns array of keys matched regex pattern. O(n) operation can have performance issues.

`KEYS\r\n<numberOdBytesOfPattern>\r\n<pattern><\r\n`

Example to get all keys

`KEYS\r\n2\r\n.*\r\n`

* COUNT

Returns number of keys

`COUNT\r\n`

Example

`COUNT\r\n`

* GGETI

If value is array `GGETI` will return element of array

`GGETI\r\n<index>\r\n<numberOfBytesOfKey>\r\n<key>\r\n`

Example of getting second element in value that represents array. Assume that key=`one` has array as value

`GGETI\r\n1\r\n3\r\none\r\n`

* GGETK

If value is map `GGETK` will return value key additional key

`GGETK\r\n<numberOfBytesOfKeyInValue>\r\n<keyInValue>\r\n<numberOfBytesOfKey>\r\n<key>\r\n`

Example. Assume that key=`one` has value {'uno':'I', 'один':'1'} then to get `I`

`GGETK\r\n3\r\nuno\r\none\r\n`

