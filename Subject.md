# Today

- GET /subject/today
- Response
```json
{
    "id" : 123,
    "title" : "ssdfsdfsdf",
    "createAt" : "2017-11-04T18:32:22"
}
```

# Subjects

- GET /subject?cursor=10
- Response
```json
{

    "cursor" : 30,
    "count" : 100,
    "datas" : [
        {
          "id" : 123,
          "title" : "ssdfsdfsdf",
          "createAt" : "2017-11-04T18:32:22"
        },
        {
          "id" : 123,
          "title" : "ssdfsdfsdf",
          "createAt" : "2017-11-04T18:32:22"
        },
        {
          "id" : 123,
          "title" : "ssdfsdfsdf",
          "createAt" : "2017-11-04T18:32:22"
        }
    ]
}
```