# 인증
## 로그인(post)
### request body
```
{
  "email": "string",
  "password": "string"
}
```
### responses
```
{
  "user": {
    "id": 1,
    name": "string",
    "email": "string",
    "employeeNumber": "string",
    "phoneNumber": "string",
    "imageUrl": "string",
    "isAdmin": true,
    "company": {
	"companyCode": "string"
	}
  },
  "accessToken": "string",
  "refreshToken": "string"
}
```
---
## 토큰 갱신(post)
### request body
```
{
  "refreshToken": "string"
}
```

### responses
```
{
  "accessToken": "string",
  "refreshToken": "string"
}
```
---
# 사용자
## 회원가입(post)
### request body
```
{
  "name": "string",
  "email": "string",
  "employeeNumber": "string",
  "phoneNumber": "string",
  "password": "string",
  "passwordConfirmation": "string",
  "company": "string",
  "companyCode": "string"
}
```
### responses
```
{
  "id": 1,
  "name": "string",
  "email": "string",
  "employeeNumber": "string",
  "phoneNumber": "string",
  "imageUrl": "string",
  "isAdmin": true,
  "company": {
	"companyCode": "string"
   }
}
```
---
## 내 정보 조회(get)
### responses
```
{
  "id": 1,
  "name": "string",
  "email": "string",
  "employeeNumber": "string",
  "phoneNumber": "string",
  "imageUrl": "string",
  "isAdmin": true,
  "company": {
	"companyCode": "string"
    }
}
```
---
## 내 정보 수정(patch)
### request body
```
{
  "employeeNumber": "string",
  "phoneNumber": "string",
  "currentPassword": "string",
  "password": "string",
  "passwordConfirmation": "string",
  "imageUrl": "string"
}
```

### responses
```
{
  "id": 1,
  "name": "string",
  "email": "string",
  "employeeNumber": "string",
  "phoneNumber": "string",
  "imageUrl": "string",
  "isAdmin": true,
  "company": {
	"companyCode": "string"
    }
}
```
---
## 회원 탈퇴(delete)
### responses
```
{
  "message": "유저 삭제 성공"
}
```
---
## 유저 삭제(delete)
### responses
```
{
  "message": "유저 삭제 성공"
}
```
