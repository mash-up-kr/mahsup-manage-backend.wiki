ENUM TYPE

## ROLE

```java
public enum Role {

    MEMBER(1, "동아리원"),
    TEAM_LEADER(2, "팀장"),
    VICE_TEAM_LEADER(3, "부팀장"),
    GENERAL_AFFAIRS(4, "총무"),
    CHIEF(6, "단장"),
    VICE_CHIEF(5, "부단장");

    private int code;
    private String description;

    Role(int code, String description) {
        this.code = code;
        this.description = description;
    }

    public int getCode() {
        return this.code;
    }

    public String getDescription() {
        return this.description;
    }
}
```

## STATUS
```java

public enum Status {

    ACTIVATED(1, "활동"),
    DEACTIVATED(2, "휴식"),
    EXITED(3, "탈퇴");

    private int code;
    private String description;

    Status(int code, String description) {
        this.code = code;
        this.description = description;
    }

    public int getCode() {
        return this.code;
    }

    public String getDescription() {
        return this.description;
    }
}
```

## TEAM

```java

public enum Team {

    BACKEND(1, "서버"),
    ANDROID(2, "안드로이드"),
    IOS(3, "아이오에스"),
    DESGIGN(4, "디자인");

    private int code;
    private String description;

    Team(int code, String description) {
        this.code = code;
        this.description = description;
    }

    public int getCode() {
        return this.code;
    }

    public String getDescription() {
        return this.description;
    }
}
```

## NOTICE TYPE
```java
public enum NoticeType {
    
    PUBLIC(1, "전체"),
    TEAM_STUDY(2, "팀 스터디"),
    PROJECT(3, "프로젝트");

    private int code;
    private String description;
    
    NoticeType(int code, String description) {
        this.code = code;
        this.description = description;
    }
    
    private int getCode() {
        return this.code;
    }

    public String getDescription() {
        return description;
    }
}
```