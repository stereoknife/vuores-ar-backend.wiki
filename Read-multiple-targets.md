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
    JSON
    {
      "elements": [
        {
          "_id": "5d52d495783cb8573a004d73",
          "updateTime": "2019-08-13T15:17:38.861+00:00",
          "name": "Target1",
          "gallery": {...}
        }
      ]
    }
