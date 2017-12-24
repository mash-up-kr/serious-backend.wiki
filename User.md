# Join

- endpoint : /user/register
- body
```json
{
    "uuid" : "sdfsdf-sdfsdfsd-sdfsdf",
    "nickname" : "sdfsdf",
    "biasType" : "EXTREME_RIGHT",
    "introduce" : "sdfsdfsdf",
    "ageRange" : 3,
    "gender" : "MALE"
}
```
- response
```json
{
    "id" : 100,
    "uuid" : "sdfsdf-sdfsdf-sdfsdf",
    "nickname" : "sdfsdf",
    "createAt" : "2017-11-04T18:32:22",
    "bias": {
        "id": 5,
        "type": "EXTREME_RIGHT"
    },
    "introduce" : "sdfsdsdf",
    "ageRange" : 3,
    "gender" : "MALE"
}
    
```