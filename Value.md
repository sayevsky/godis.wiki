In godis value stored as struct in-memory and can be string, array, map or int. To get from and send to client values should be (de)serialized.

Protocol for values:

* string

Strings starts with `@`

`@<numberOfBytes>\r\n<string>\r\n`

Example for `golang`:

`@6\r\ngolang\r\n`

* array

Array starts with `*`

`*<size of array>\r\n<sizeOfBytesOfFirstElement>\r\n<First element>\r\n ... <sizeOfBytesOfLastElement>\r\n<LastElement>\r\n"`

Example of array ['one','two','three']

`*3\r\n3\r\none\r\ntwo\r\nthree\r\n`

* map

Maps starts with `>`

`><size of dict>\r\n<sizeOfBytesOfFirstKey>\r\n<First key>\r\n<sizeOfBytesOfFirstValue>\r\n<First value>\r\n...<sizeOfBytesOfLastKey>\r\n<Last key>\r\n<sizeOfBytesOfLastValue>\r\n<Last value>\r\n`

Example of map {"one": "1", "two": "2"}

`>2\r\n3\r\none\r\n1\r\n1\r\n3\r\ntwo\r\n1\r\n2\r\n`

* int

Integers starts with `$`

`$<int>\r\n`

Example of 5:

`$5\r\n`