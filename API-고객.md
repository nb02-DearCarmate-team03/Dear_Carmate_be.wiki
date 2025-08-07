## 고객 등록(post)
### request body
```
{
  "name": "string",
  "gender": "male | female",
  "phoneNumber": "string",
  "ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
  "region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
  "email": "string",
  "memo": "string"
}
```
### responses
```
{
  "id": 123,
  "name": "string",
  "gender": "male | female",
  "phoneNumber": "string",
  "ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
  "region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
  "email": "string",
  "memo": "string",
  "contractCount": 0
}
```
---
## 고객 목록 조회(get)
### responses
```
{
  "currentPage": 1,
  "totalPages": 5,
  "totalItemCount": 50,
  "data": [
	{
	  "id": 1,
	  "name": "string",
	  "gender": "male | female",
	  "phoneNumber": "string",
	  "ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
	  "region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
	  "email": "string",
	  "memo": "string",
	  "contractCount": 0
	 },
	{
	  "id": 2,
	  "name": "string",
	  "gender": "male | female",
	  "phoneNumber": "string",
	  "ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
	  "region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
	  "email": "string",
	  "memo": "string",
	  "contractCount": 0
	}
    ],
}
```
---
## 고객 수정(patch)
### request body
```
{
  "name": "string",
  "gender": "male | female",
  "phoneNumber": "string",
  "ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
  "region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
  "email": "string",
  "memo": "string"
}
```
### responses
```
{
  "id": 123,
  "name": "string",
  "gender": "male | female",
  "phoneNumber": "string",
  "ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
  "region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
  "email": "string",
  "memo": "string",
  "contractCount": 0
}
```
---
## 고객 삭제(delete)
### responses
```
{
  "message": "고객 삭제 성공"
}
```
---
## 고객 상세 정보 조회(get)
### responses
```
{
  "id": 123,
  "name": "string",
  "gender": "male | female",
  "phoneNumber": "string",
  "ageGroup": "10대 | 20대 | 30대 | 40대 | 50대 | 60대 | 70대 | 80대",
  "region": "서울 | 경기 | 인천 | 강원 | 충북 | 충남 | 세종 | 대전 | 전북 | 전남 | 광주 | 경북 | 경남 | 대구 | 울산 | 부산 | 제주",
  "email": "string",
  "memo": "string",
  "contractCount": 0
}
```
---
## 고객 데이터 대용량 업로드(post)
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