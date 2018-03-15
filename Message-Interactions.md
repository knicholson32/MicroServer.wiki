# Messages
MicroServer relies on a series of correctly formed Websocket messages in JSON format. The complete command list and response messages are outlined in this document.

## Message Format
Messages follow a very strict format. All requests and responses are handled via the JSON format, which is very easily accessible in Javascript. 

#### Example Client -> Server Message

```JSON
{"key":"42d14bdbb34346cf8d8004c218ec2c05","request":["tree","./"],"callback":"JuOGQrJalj"}
```
Expanded:
```JSON
{
 "key":"42d14bdbb34346cf8d8004c218ec2c05",
 "request":["tree","./"],
 "callback":"JuOGQrJalj"
}
```
- `key`: This field is for the pairing key. More information about this field can be found in the "Pairing Key" section.
- `request`: This field is for holding the request command, as well as accompanying arguments. This field _must_ be an array of strings. More info on commands and their use of the `request` field in the "Commands" section.
- `callback`: This field is a general purpose field, normally used for a callback ID. The client can include whatever information deemed necessary, and the response for this particular message will contain the exact same text in the response `callback` field.

#### Example Server -> Client Message
```JSON
{
 "code":1,
 "msg":"200 OK",
 "data":
  [
   {
    "type":"file",
    "path":"file1.txt",
    "ext":".txt",
    "hash":"file_name_hash",
    "fp":"file_fingerprint"
   },
   {
    "type":"dir",
    "path":"tmp",
    "ext":"",
    "hash":"dir_name_hash",
    "fp":""
   }
 ],
 "callback":"callback_here",
 "cmd":"tree"
}
```
- `code`: Server response code, as defined in the "Response Codes" section.
- `msg`: Text representation of the response code, or a description of an error.
- `data`: Array or object of returned data. Varies for each command.
- `callback`: Returned callback string from client request.
- `cmd`: Command that this response is fulfilling. For example, a `tree` request would yield a `tree` response.

## Pairing Key
To ensure the server is only taking to valid clients, a pairing key is used. This key requires a username, a password, and a session ID. All users must be configured in the server config before they can be used.
### Username and Password
Upon wanting to connect to MicroServer, prompt the user for a username and password. These will be used, along with the Session ID, to create the pairing key. The single default username and password is `root` and `password`.
### Session ID
Upon initial connect to MicroServer, the client will receive a _Key Pairing_ message. This message follows the format below:
```JSON
{"code": 6, "msg": "Key Set", "data": "gy2o61nxy"}
```
Expanded:
```JSON
{
 "code": 6, 
 "msg": "Key Set", 
 "data": "gy2o61nxy"
}
```
Notice that the response code `6` was returned, specifying a pairing key message. The string in the `data` field is the session ID, and is the second source of data needed to create the pairing key. In the example above, the session ID is `gy2o61nxy`

### Pairing Key Creation
Once the _Key Pairing_ message has been received, the client can generate the pairing key for later use. 
1. Generate the pairing string: `username`+'\_'+`password`+'\_'+`session_id`. 
An example of this with the above example data is: "`root_password_gy2o61nxy`" (No spaces or newlines.)
2. Run an MD5 hash on this string. [More information on MD5 hashes](https://en.wikipedia.org/wiki/MD5). Many libraries exist for all languages to generate this hash. [MD5 for NPM](https://www.npmjs.com/package/md5), [MD5 for Browser](https://github.com/blueimp/JavaScript-MD5).
3. Save the result as the pairing string. For all messages to the server, use this result in the `key` field. This will tell the server which user each connection is.

## Response Codes
MicroServer uses response codes to directly inform the client the status of the request:

| Code | Meaning                                        |
| -----|:----------------------------------------------:|
| 0    | Refused connection, probably too many clients. |
| 1    | Successful request process.                    |
| 2    | Unknown command.                               |
| 3    | Malformed message.                             |
| 4    | Invalid pairing key.                           |
| 5    | General error.                                 |
| 6    | Initial key pairing.                           |
| 7    | File/Directory update.                         |

## Commands
Many commands exist to facilitate the usage of the file system:

### `tree`
The `tree` command can be used to get every file and directory present on the server. This is useful for generating a file tree on the client machine.
#### Example Request:
``` JSON
{
 "key":"pairing_key_here",
 "request":["tree","./"],
 "callback":"callback_here"
}
```
`request` takes an array with 2 arguments:
- `0`: This specifies that the client is requesting a `tree` command.
- `1`: This specifies the directory for which to start the tree at. 

#### Example Response:
Files and directories will be recursively scanned, and the following response will be generated:
```JSON
{
 "code":1,
 "msg":"200 OK",
 "data":
  [
   {
    "type":"file",
    "path":"file1.txt",
    "ext":".txt",
    "hash":"file_name_hash",
    "fp":"file_fingerprint"
   },
   {
    "type":"dir",
    "path":"tmp",
    "ext":"",
    "hash":"dir_name_hash",
    "fp":""
   }
 ],
 "callback":"callback_here",
 "cmd":"tree"
}
```

All files and directories are presented in array format, in the `data` field. Each file/directory contains:
- `type`: Entity type. Can be "`file`" or "`dir`".
- `path`: Full path to the entity.
- `ext`: File extension, if applicable.
- `hash`: File name hash.
- `fp`: Hash of file contents. Can be used as a fingerprint to detect file changes.

### `load`
The `load` command can be used to get get a file on the server. This is how files are retrieved from the server.
#### Example Request:
``` JSON
{
 "key":"pairing_key_here",
 "request":["load","utf-8","file.txt"],
 "callback":"callback_here"
}
```
`request` takes an array with 3 arguments:
- `0`: This specifies that the client is requesting a `load` command.
- `1`: This specifies what encoding the client is requesting. [Information on encoding.](https://www.wikiwand.com/en/Character_encoding)
- `2`: This specifies the file for which to load. A full file path is expected, similar to how files are listed with the `tree` command.

#### Example Response:
The following response will be generated upon a successful load:
```JSON
{
 "code":1,
 "msg":"200 OK",
 "data":
  {
   "name":"file1.txt",
   "size":19,
   "enc":"utf-8",
   "data":"This is filler text"
  },
 "callback":"callback_here",
 "cmd":"load"
}
```

The returned file is presented in the following format:
- `name`: File name. Does not use full path.
- `size`: Size (in bytes) of the requested file.
- `enc`: The current encoding being used. This will be the same as the requested encoding.
- `data`: File data. Depends slightly on the encoding, but in most cases, this will be in string form.

### `save`
The `save` command can be used to save or update a file on the server.
#### Example Request (Overwrite):
``` JSON
{
 "key":"pairing_key_here",
 "request":["save","utf-8","./file1.txt","file update!"],
 "callback":"callback_here"
}
```
`request` takes an array with 4 arguments:
- `0`: This specifies that the client is requesting a `save` command.
- `1`: This specifies what encoding the client is requesting. [Information on encoding.](https://www.wikiwand.com/en/Character_encoding)
- `2`: This specifies the file for which to save. A full file path is expected, similar to how files are listed with the `tree` command.
- `3`: This specifies the actual data to save, in the encoding specified in argument `1`.

#### Example Request (Append):
``` JSON
{
 "key":"pairing_key_here",
 "request":["save","append","./file1.txt","file append!"],
 "callback":"callback_here"
}
```
`request` takes an array with 4 arguments:
- `0`: This specifies that the client is requesting a `save` command.
- `1`: This specifies what encoding the client is requesting. [Information on encoding.](https://www.wikiwand.com/en/Character_encoding) Since `append` was specified in this case, `utf-8` is used.
- `2`: This specifies the file for which to save. A full file path is expected, similar to how files are listed with the `tree` command.
- `3`: This specifies the actual data to save, in the encoding specified in argument `1`.

#### Example Response:
The following response will be generated upon a successful save:
```JSON
{
 "code":1,
 "msg":"200 OK",
 "data":[],
 "callback":"callback_here",
 "cmd":"save"
}
```

No data is returned with this command. The successful response code signifies a successful file save.

### `delete`
The `delete` command can be used to delete a file or directory on the server.
#### Example Request:
``` JSON
{
 "key":"pairing_key_here",
 "request":["delete","./file1.txt"],
 "callback":"callback_here"
}
```
`request` takes an array with 2 arguments:
- `0`: This specifies that the client is requesting a `delete` command.
- `1`: This specifies the file for which to delete. A full file path is expected, similar to how files are listed with the `tree` command.

_Note that this command will not ask for confirmation, and there is no way to undo a file or folder delete._

#### Example Response:
The following response will be generated upon a successful file delete:
```JSON
{
 "code":1,
 "msg":"200 OK",
 "data":[],
 "callback":"callback_here",
 "cmd":"delete"
}
```

No data is returned with this command. The successful response code signifies a successful file delete. 

### `move`
The `move` command can be used to move a file or directory to another location on the server.
#### Example Request:
``` JSON
{
 "key":"pairing_key_here",
 "request":["move","./file1.txt","./tmp/file2.txt"],
 "callback":"callback_here"
}
```
`request` takes an array with 3 arguments:
- `0`: This specifies that the client is requesting a `delete` command.
- `1`: This specifies the file for which to move. A full file path is expected, similar to how files are listed with the `tree` command.
- `2`: This specifies the location for which to move the file to. A full file path is expected, similar to how files are listed with the `tree` command.

#### Example Response:
The following response will be generated upon a successful file move:
```JSON
{
 "code":1,
 "msg":"200 OK",
 "data":[],
 "callback":"callback_here",
 "cmd":"move"
}
```

No data is returned with this command. The successful response code signifies a successful file move.

### `copy`
The `copy` command can be used to copy a file on the server to another location.
#### Example Request:
``` JSON
{
 "key":"pairing_key_here",
 "request":["copy","./file1.txt","./tmp/file2.txt"],
 "callback":"callback_here"
}
```
`request` takes an array with 3 arguments:
- `0`: This specifies that the client is requesting a `delete` command.
- `1`: This specifies the file for which to copy. A full file path is expected, similar to how files are listed with the `tree` command.
- `2`: This specifies the location for which to copy the file to. A full file path is expected, similar to how files are listed with the `tree` command.

#### Example Response:
The following response will be generated upon a successful file copy:
```JSON
{
 "code":1,
 "msg":"200 OK",
 "data":[],
 "callback":"callback_here",
 "cmd":"copy"
}
```

No data is returned with this command. The successful response code signifies a successful file copy.

### `fingerprint`
The `fingerprint` command can be used to retrieve the fingerprint hash from a file on the server. Directories will return a hash of `""`.
#### Example Request:
``` JSON
{
 "key":"pairing_key_here",
 "request":["fingerprint","./file1.txt"],
 "callback":"callback_here"
}
```
`request` takes an array with 2 arguments:
- `0`: This specifies that the client is requesting a `delete` command.
- `1`: This specifies the file for which to retrieve the fingerprint.

#### Example Response:
The following response will be generated upon a successful file fingerprint retrieval:
```JSON
{
 "code":1,
 "msg":"200 OK",
 "data":"file_hash_here",
 "callback":"callback_here",
 "cmd":"copy"
}
```

The returned fingerprint is presented in the following format:
- `0`: File fingerprint

## File Change Broadcast
Any time a file is changed by a user of the MicroServer file system, all other users are notified of a file change. The message take the following format:
```JSON
{
 "code":7,
 "msg":"directory/file update",
 "data":["./my_path/here.txt","this is the file data","update"],
 "callback":"file_tree_refresh",
 "cmd":"file_tree_refresh",
 "fp":"file_fingerprint"
}
```
`data` contains an array with 3 arguments:
- `0`: The path of the file that has been updated.
- `1`: The data that the file now contains. Note that this sends the entire file.
- `2`: The type of interaction this broadcast contains. 

The supported interaction types (arg `2`) are balow:

- `update` signifies a file update. The contents of the update will be passed in as arg `1`.
- `delete` signifies a file delete. Arg `1` will be empty.
- `move` signifies a file move. Arg `1` will be the new path to the file.
- `copy` signifies a file copy. Arg `1` will be the path to the new file.

Note that both `callback` and `cmd` are set to "file_tree_refresh". Since this message is not a response to a query, the `callback` and `cmd` fields are set by MicroServer.

