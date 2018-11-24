## Member Login API

### Request
- endpoint: POST /api/v1/login
- body:
```json
{
  "email": "email",
  "password": "password"
}
```

### Response
- status code: 200
```json
{
  "name": "name",
  "email": "email",
  "password": "password",
  "team": "BACKEND",
}
```

### 참고사항
- 해커톤에서는 어떤 아이디와 패스워드로 로그인해도 성공 처리합니다.
