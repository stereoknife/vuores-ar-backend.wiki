## Base url
The base url for all endpoints is
`/api/v1`
## GET
### /[target, gallery, content, file]/:id
**Url params**
* `id` the mongodb id of the object to retrieve (overrides query)

**Query params**
* `id (string)` the mongodb id of the object to retrieve (overridden by query)

**Returns**
* A single target in json format with all fields populated
### /[targets, galleries, contents, files]
**Query params**
* `findKey (string)` Key to search database by
* `findVal` Value corresponding to the given key
* `asObject (bool)` whether to wrap the response array in a json object

**Returns**
* Array of target/s or object with an array as its single element
## POST
### /target

TODO
