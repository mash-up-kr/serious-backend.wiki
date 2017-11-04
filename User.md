# Join

- endpoint : /user/register
- body
```java
public class UserJoinCommand {
    
    private String uuid;
    private String nickname;
    private UserColor color;
    private String introduce;
    private int age;
    private Gender gender;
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