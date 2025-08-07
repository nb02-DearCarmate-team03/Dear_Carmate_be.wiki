## 계약 등록(post)
### request body
```
{
  "carId": 1,
  "customerId": 2,
  "meetings": [
	{
	  "date": "2024-02-22",
	  "alarms": [
		"2024-02-22T09:00:00",
		"2024-02-21T09:00:00"
	   ]
	}
    ]
}
```
### responses
```
{
  "id": 1
  "status": "carInspection",
  "resolutionDate": "2024-02-22T09:00:00",
  "contractPrice": 20000000,
  "meetings": [
	{
	"date": "2024-02-22",
	"alarms": [
	  "2024-02-22T09:00:00",
	  "2024-02-21T09:00:00"
		]
	},
	"user": {
	  "id": 1,
	  "name": "string"
	},
	"customer": {
	  "id": 5,
	  "name": "string"
	},
	"car": {
	  "id": 6,
	  "model": "string"
	}
    ]
}
```
---
## 계약 목록 조회(get)
### responses
```
{
  "carInspection": {
    "totalItemCount": 50,
	"data": [
	{
	"id": 1,
	"car": {
	    "id": 1,
	    "model": "K5"
	},
	 "customer": {
	    "id": 1,
	    "name": "최효정"
	},
	 "user": {
	    "id": 1,
	    "name": "김연우"
	},
	 "meetings": [
		{
		"date": "2024-02-22",
		"alarms": [
			"2024-02-22T09:00:00.000Z",
			"2024-02-21T09:00:00.000Z"
			]
		}
				],
	 "contractPrice": 2000000
	 "resolutionDate": "2024-02-22T07:47:49.803Z",
	 "status": "string"
	    },
	...
	]
     },
  "priceNegotiation": {
    "totalItemCount": 20,
    "data": [...]
    },
    ...
}
```
---
## 계약 수정(patch)
### request body
```
{
  "status": "carInspection | priceNegotiation | contractDraft | contractSuccessful | contractFailed",
  "resolutionDate": "2024-02-22T09:00:00",
  "contractPrice": 20000000,
  "meetings": [
	{
	  "date": "2024-02-22",
	  "alarms": [
		  "2024-02-22T09:00:00",
		  "2024-02-21T09:00:00"
		]
	   },
	],
  "contractDocuments": [
	{
	  "id": 1,
	   "fileName": "Contract File 1"
	 },
	{
	   "id": 2,
	   "fileName": "Contract File 1"
	 }
	],
    "userId": 2,
    "customerId": 3,
    "carid": 4
    ]
}
```
### responses
```
{
  "id": 1
  "status": "carInspection | priceNegotiation | contractDraft | contractSuccessful | contractFailed",
  "resolutionDate": "2024-02-22T09:00:00",
  "contractPrice": 20000000,
  "meetings": [
	{
	  "date": "2024-02-22",
	  "alarms": [
		  "2024-02-22T09:00:00",
		  "2024-02-21T09:00:00"
		  ]
	 },
	  "user": {
	    "id": 1,
	    "name": "string"
	 },
	  "customer": {
	    "id": 5,
	    "name": "string"
	  },
	  "car": {
	    "id": 6,
	    "model": "string"
	  }
     ]    
}
```
---
## 계약 삭제(delete)
### responses
```
{
  "message": "계약 삭제 성공"
}
```
---
## 계약용 차량 목록 조회(get)
### responses
```
[
  {
    "id": 1,
    "data": "레이(01더 0101)"
  },
  {
    "id": 2,
    "data": "레이(01가 1818)"
  },
  {
    "id": 3,
    "data": "레이(22구 1234)"
  },
     ...
]
```
---
## 계약용 고객 목록 조회(get)
### responses
```
[
  {
    "id": 1,
    "data": "최효정(hjhj@codeit.com)"
  },
  {
    "id": 2,
    "data": "김이박(kip@codeit.com)"
  },
  {
    "id": 3,
    "data": "최홍만(hm@codeit.com)"
  },
     ...
]
```
---
## 계약용 유저 목록 조회(get)
### responses
```
[
  {
    "id": 1,
    "data": "최효정(hjhj@codeit.com)"
  },
  {
    "id": 2,
    "data": "김이박(kip@codeit.com)"
  },
  {
    "id": 3,
    "data": "최홍만(hm@codeit.com)"
  },
     ...
]
```