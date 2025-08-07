## 차량 등록(post)
### request body
```
{
  "carNumber": "string",
  "manufacturer": "기아 | 쉐보레",
  "model": "K5 | 스파크",
  "manufacturingYear": 2020,
  "mileage": 30,
  "price": 1000000,
  "accidentCount": 1,
  "explanation": "string",
  "accidentDetails": "string"
}
```
### responses
```
{
  "id": 123,
  "carNumber": "string",
  "manufacturer": "기아 | 쉐보레",
  "model": "K5 | 스파크",
  "type": "세단 | 경차 | SUV",
  "manufacturingYear": 2020,
  "mileage": 30,
  "price": 1000000,
  "accidentCount": 1,
  "explanation": "string",
  "accidentDetails": "string",
  "status": "possession"
}
```
---

## 차량 목록 조회(get)
### responses
```
{
  "currentPage": 1,
  "totalPages": 5,
  "totalItemCount": 50,
  "data": [
	{
	  "id": 1,
	  "carNumber": "string",
	  "manufacturer": "string",
	  "model": "string",
	  "type": "string",
	  "manufacturingYear": 2020,
 	  "mileage": 30,
	  "price": 1000000,
	  "accidentCount": 1,
	  "explanation": "string",
	  "accidentDetails": "string",
	  "status": "possession | contractProceeding | contractCompleted"
	},
	{
	  "id": 2,
	  "carNumber": "string",
	  "manufacturer": "string",
	  "model": "string",
	  "type": "string",
	  "manufacturingYear": 2020,
	  "mileage": 30,
	  "price": 1000000,
	  "accidentCount": 1,
	  "explanation": "string",
	  "accidentDetails": "string",
	  "status": "possession | contractProceeding | contractCompleted"
	}
  ],
}
```
---

## 차량 수정(patch)
### request body
```
{
  "carNumber": "string",
  "manufacturer": "기아 | 쉐보레",
  "model": "K5 | 스파크",
  "manufacturingYear": 2020,
  "mileage": 30,
  "price": 1000000,
  "accidentCount": 1,
  "explanation": "string",
  "accidentDetails": "string"
}
```
### responses
```
{
  "id": 123,
  "carNumber": "string",
  "manufacturer": "기아 | 쉐보레",
  "model": "K5 | 스파크",
  "type": "세단 | 경차 | SUV",
  "manufacturingYear": 2020,
  "mileage": 30,
  "price": 1000000,
  "accidentCount": 1,
  "explanation": "string",
  "accidentDetails": "string",
  "status": "possession | contractProceeding | contractCompleted"
}
```
---

## 차량 삭제(delete) 
### responses
```
{
  "message": "차량 삭제 성공"
}
```
---

## 차량 상세 정보 조회(get) 
### responses
```
{
  "id": 123,
  "carNumber": "string",
  "manufacturer": "string",
  "model": "string",
  "type": "string",
  "manufacturingYear": 2020,
  "mileage": 30,
  "price": 1000000,
  "accidentCount": 1,
  "explanation": "string",
  "accidentDetails": "string",
  "status": "possession | contractProceeding | contractCompleted"
}
```
---
## 차량 데이터 대용량 업로드(post)
### request body
```
{
  "file": "File"
}
```

### responses 
```
{
  "message": "성공적으로 등록되었습니다"
}
```
---
## 차량 모델 목록 조회(get)
### responses
```
{
  "data":[
    {
	 "manufacturer": "기아",
	 "model": [
	    "K3",
	    "K5",
	    "K7",
	    "K9",
	    "K8"
	    ]
     },
     {
	 "manufacturer": "현대",
	 "model": [
	    "그랜저",
	    "아반떼",
	    "소나타",
	    "투싼",
	    "베뉴"
	    ]
     }
]
```


