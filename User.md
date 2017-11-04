# Join

- endpoint : /user/register
- body
```json
{
    "uuid" : "sdfsdf-sdfsdfsd-sdfsdf",
    "nickname" : "sdfsdf",
    "color" : "EXTREME_RIGHT",
    "introduce" : "sdfsdfsdf",
    "age" : 30,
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
    "color" : {
        "id" : 23,
        "type" : "EXTREME_LEFT",
        "code" : "#232323"
    },
    "introduce" : "sdfsdsdf",
    "age" : 30,
    "gender" : "MALE"
}
    
```