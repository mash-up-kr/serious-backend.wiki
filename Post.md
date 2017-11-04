# create

- POST /post/{subjectId}
- Header : ("userId", 23234234)
- Body
``` json
{
    "title" : "sdfsdf",
    "contents" : "sdfsdfsdfsdf",
    "vote" : "AGREE",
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
        "color" : {
            "id" : 23,
            "type" : "EXTREME_LEFT",
            "code" : "#232323"
        },
        "introduce" : "sdfsdsdf",
        "age" : 30,
        "gender" : "MALE"  
    },
    "vote" : {
        "id" : 23,
        "type" : "AGREE"
    },
    "enableChat" : true
}
```