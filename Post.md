# create

- POST /post/{subjectId}
- Header : ("userId", 23234234)
- Body
``` json
{
    "title" : "sdfsdf",
    "contents" : "sdfsdfsdfsdf",
    "reaction" : "AGREE",
    "enbaleChat" : false
}
```
- Response
``` json
{
    "id" : 30,
    "title" : "sdfsdfsdf",
    "contents" : "asdfasdf",
    "subject" : {
        "id" : 123,
        "title" : "ssdfsdfsdf",
        "createAt" : "2017-11-04T18:32:22"
    },
    "user" : {
        "id" : 100,
        "uuid" : "sdfsdf-sdfsdf-sdfsdf",
        "nickname" : "sdfsdf",
        "createAt" : "2017-11-04T18:32:22",
        "bias" : {
            "id" : 23,
            "type" : "EXTREME_LEFT"
        },
        "introduce" : "sdfsdsdf",
        "age" : 30,
        "gender" : "MALE"  
    },
    "reaction" : {
        "id" : 1,
        "type" : "AGREE"
    }
}
```