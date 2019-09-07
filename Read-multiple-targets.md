    GET /targets?findKey=:string&findVal=:string&asObject=:bool
Returns an array of target objects

## Parameters
### Query Parameters
Name|Type|Required|Example|Description
---|---|---|---|---
findKey|String|No|`findKey=name`
findVal|?|No|`findVal=Target1`
asObject|Bool|No|`asObject=true`|Wraps the array in an object before sending it

## Example
### Request
```
GET /targets?findKey=:name&findVal=:Target1&asObject=:true
```

### Body
```javascript
{
  "elements": [
    {
      "_id": "5d52d495783cb8573a004d73",
      "name": "Target1",
      "updateTime": "2019-08-13T15:17:38.861+00:00",
      "gallery": {...gallery}
    }
  ]
}
```

### Response
```
201
```