    GET /targets?findKey=:findKey&findVal=:findVal&asObject=:asObject
Returns an array of target objects

## Parameters
### URI Parameters
Name|Type|Required|Example|Description
---|---|---|---|---
findKey|String|No|`findKey=name`
findVal|?|No|`findVal=Target1`
asObject|Bool|No|`asObject=true`|Wraps the array in an object before sending it

## Example
### Request
    http://api.[domain]/v1/target?findKey=name&findVal=Target1&asObject=true

### Response
    {
      todo
    }
