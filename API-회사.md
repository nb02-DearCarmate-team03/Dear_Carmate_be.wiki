
## 회사 등록(post)
### request body
```
{
  "companyName": "string",
  "companyCode": "string"
}
```
### responses 
```
{
  "id": 1,
  "companyName": "string",
  "companyCode": "string",
  "userCount": 3
}
```
---

## 회사 목록 조회(get)
### responses
```
{
  "currentPage": 1,
  "totalPages": 2,
  "totalItemCount": 6,
  "data": [
     {
	"id": 1,
	"companyName": "string",
	"companyCode": "string",
	"userCount": 3
     },
	...
   ]
}
```
---

## 회사별 유저 조회(get)
```
{
  "currentPage": 1,
  "totalPages": 2,
  "totalItemCount": 6,
  "data": [
     {
	"id": 1,
	"name": "string",
	"email": "string",
	"employeeNumber": "string",
	"phoneNumber": "string",
	"company": {
		"companyName": "string"
		}
     },
	...
   ]
}
```
---

## 회사 수정(patch)
### request body
```
{
  "companyName": "string",
  "companyCode": "string"
}
```
### responses 
```
{
  "id": 1,
  "companyName": "string",
  "companyCode": "string",
  "userCount": 3
}
```
---

## 회사 삭제(delete)
```
{
  "message": "회사 삭제 성공"
}
```

