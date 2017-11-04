# get feed

- GET /feed/{subjectId}?cursor=330
- Response
```json
{

    "cursor" : 340,
    "count" : 100,
    "datas" : [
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
        },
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
        },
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
    ]
}
```

# get feed mine

- GET /feed/mine?cursor=330
- Header (userId, 12123)
- Response
```json
{

    "cursor" : 340,
    "count" : 100,
    "datas" : [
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
        },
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
        },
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
    ]
}
```
