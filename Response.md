If command is not async response will be created.
Response has status and [value](https://github.com/sayevsky/godis/wiki/Value)

Status can be `-` meaning error status with following string value as error message or `+` meaning success status with following value.

If requested value do not exist `godis` will return error *not exist* as follow:

`-\r\n@2\r\nNE\r\n`

If there was requested `GGETI` (get element in value) it was assumed that value is array. If it's not *wrong type* error will be returned

`-\r\n@2\r\nWT\r\n`

Example of success response. If string value `uno` was requested it will be returned as follow:

`+\r\n@3\r\nuno\r\n`
