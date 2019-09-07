# Read single target
    GET /target/:id
    GET /target?id=:id
Returns a single target object

## Parameters
### URI Parameters
Name|Type|Required|Example
---|---|---|---
id|Hexadecimal|Yes|`id=5d3ed13de7074204334cd57d`

## Example
### Request
    http://api.[domain]/v1/target/5d3ed13de7074204334cd57d
    http://api.[domain]/v1/target?id=5d3ed13de7074204334cd57d

### Response
   {
      todo
   }
