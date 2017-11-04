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