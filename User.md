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
```java

    private int id;
    private String uuid;
    private String nickname;
    private LocalDateTime createAt;
    private UserColorModel color;
    private String introduce;
    private int age;
    private Gender gender;
```