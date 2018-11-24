## Member Register API

### Request
- endpoint: POST /api/v1/register/member
- body:
```json
{
  "name": "name",
  "email": "email",
  "password": "password",
  "team": "BACKEND",
}
```

### Response
- status code: 200
- body
```json
{
  "name": "name",
  "email": "email",
  "password": "password",
  "team": "BACKEND",
}

```### 참고사항
- 회원가입시 회원의 상태는 default로 ACTIVATED 입니다.
- 회원가입시 회원의 role은 default로 MEMBER입니다.

### EXCEPTION
wait..
