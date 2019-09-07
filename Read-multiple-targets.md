    GET /targets?findKey=:string&findVal=:string&asObject=:bool
Returns an array of target objects

## Parameters
### Query Parameters
Name|Type|Required|Example|Description
---|---|---|---|---
name|String|Yes|`"name": "New Target"`|Name of the new target
gallery|Object Id|No|`"gallery": "5d52d495783cb8573a004d73"`|Id of the gallery to attach to the target

## Example
### Request
    POST http://api.[domain]/v1/target

### Body
```json
{
  "name": "New Target",
  "gallery": "5d52d495783cb8573a004d73"
}
```

### Response
```
201
```