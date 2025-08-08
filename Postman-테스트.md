### 🔐 인증 API 테스트

| 기능         | API                   | 응답   | Postman |
|--------------|------------------------|--------|----------|
| 로그인       | POST /auth/login       | 200 OK | 🟢 성공   |
| 토큰 재발급  | POST /auth/refresh     | 200 OK | 🟢 성공   |

- 로그인
<img width="1494" height="626" alt="image" src="https://github.com/user-attachments/assets/e4ccca96-0956-406c-a908-6272531e0e3a" />

-  토큰 재발급
<img width="1479" height="446" alt="image" src="https://github.com/user-attachments/assets/cd77f947-0ec2-4e10-8fc3-18a7a7b88e24" />

### 👤 유저 API 테스트

| 기능            | API                          | 응답   | Postman |
|-----------------|------------------------------|--------|----------|
| 회원가입         | POST /users                   | 201 OK | 🟢 성공   |
| 내 정보 조회     | GET /users/me                 | 200 OK | 🟢 성공   |
| 내 정보 수정     | PATCH /users/me               | 200 OK | 🟢 성공   |
| 회원 탈퇴        | DELETE /users/me              | 200 OK | 🟢 성공   |
| 유저 삭제        | DELETE /users/{userId}        | 200 OK | 🟢 성공   |

* 회원가입
<img width="1481" height="681" alt="image" src="https://github.com/user-attachments/assets/c1868f6a-192c-4578-a6c2-22c2988957d9" />

* 내 정보 조회 
<img width="1492" height="473" alt="image" src="https://github.com/user-attachments/assets/926cb774-1bb0-4c21-a2de-30cf841dcbd8" />

* 내 정보 수정 
<img width="1485" height="627" alt="image" src="https://github.com/user-attachments/assets/a55bbb5c-ae09-4c35-a3cb-b9dbf46796d2" />

* 회원 탈퇴
<img width="1488" height="350" alt="image" src="https://github.com/user-attachments/assets/92c7f79f-d20a-4cf8-b915-749e30d754be" />

* 유저 삭제 (관리자로 로그인 후) 
<img width="1487" height="316" alt="image" src="https://github.com/user-attachments/assets/cfe2bfab-a0ee-4646-8b65-341ced6e5522" />

### 📎 대시보드 API 테스트

| 기능         | API                   | 응답   | Postman |
|--------------|----------------------|--------|----------|
| 통계 조회    | GET /dashboard        | 200 OK | 🟢 성공  |

* 통계 조회
<img width="1480" height="818" alt="image" src="https://github.com/user-attachments/assets/19926a12-3a7e-4a59-af8d-dae075b188a2" />

### 📷 이미지 API 테스트

| 기능          | API                  | 응답   | Postman |
|---------------|----------------------|--------|---------|
| 이미지 생성 URL| POST /images/upload  |        | 🟢     |

-- 테스트 예정 --



### 🏣 회사 API 테스트

| 기능            | API                                | 응답   | Postman |
|-----------------|------------------------------------|--------|----------|
| 회사 등록        | POST /companies                   | 201 OK | 🟢 성공   |
| 회사 목록 조회   | GET /companies                    | 200 OK | 🟢 성공   |
| 회사별 유저 조회 | GET /companies/users             | 200 OK | 🟢 성공   |
| 회사 수정       | PATCH /companies/{companyId}     | 200 OK | 🟢 성공   |
| 회사 삭제       | DELETE /companies/{companyId}    | 200 OK | 🟢 성공   |

* 회사등록
<img width="921" height="482" alt="image" src="https://github.com/user-attachments/assets/929f79eb-2eb2-4d16-9089-effcddb396d3" />

* 회사 목록 조회
<img width="1487" height="937" alt="image" src="https://github.com/user-attachments/assets/16a03df8-dc60-498f-b8dd-a037146bd15c" />

* 회사별 유저 조회 
<img width="1481" height="927" alt="image" src="https://github.com/user-attachments/assets/1851d967-4476-4f62-822a-7b29e5c8f156" />

* 회사 수정
<img width="782" height="395" alt="image" src="https://github.com/user-attachments/assets/8f9da610-c421-4c62-9772-bd0dedb06bfc" />
 
* 회사 삭제
<img width="782" height="375" alt="image" src="https://github.com/user-attachments/assets/9148b135-9f93-4b00-84e6-deb4c4dfa5b3" />


### 🚜 차량 API 테스트

| 기능                      | API                               | 응답   | Postman  |
|--------------------------|-----------------------------------|--------|----------|
| 차량 등록                 | POST /cars                        | 201 OK | 🟢 성공 |
| 차량 목록 조회            | GET /cars                         | 200 OK | 🟢 성공 |
| 차량 수정                 | PATCH /cars/{carId}               | 200 OK | 🟢 성공 |
| 차량 삭제                 | DELETE/cars/{carId}               | 200 OK | 🟢 성공 |
| 차량 상세 정보 조회        | GET /cars/{carId}                 | 200 OK | 🟢 성공 |
| 차량 데이터 대용량 업로드  | POST /cars/upload                 |  200 OK | 🟢 성공 | 
| 차량 모델 목록 조회       | GET /cars/models                   | 200 OK | 🟢 성공 |

* 차량 등록 
<img width="1483" height="733" alt="image" src="https://github.com/user-attachments/assets/a9d74253-f10c-47d7-a031-cbd2f9dad246" />

* 차량 목록 조회 
<img width="1490" height="921" alt="image" src="https://github.com/user-attachments/assets/5caf2850-a77a-40c3-8ab7-72dcdcbab49f" />

* 차량 수정 
<img width="1485" height="783" alt="image" src="https://github.com/user-attachments/assets/be190d46-8352-4a26-b315-eccc21d75939" />

* 차량 삭제
<img width="918" height="331" alt="image" src="https://github.com/user-attachments/assets/bdc3db40-2e23-46b8-98c8-23c5f1bd4435" />

* 차량 상세 정보 조회
<img width="1484" height="540" alt="image" src="https://github.com/user-attachments/assets/bea63360-3f54-4ba2-9942-da221e8ff9ab" />

* 차량 데이터 대용량 업로드
<img width="1486" height="467" alt="csv 업로드 테스트" src="https://github.com/user-attachments/assets/fd760054-8f60-4fe8-bc8f-d70ef35441a3" />


* 차량 모델 목록 조회
<img width="1483" height="871" alt="image" src="https://github.com/user-attachments/assets/b5e0dead-bce5-4bd1-bafb-6dd06ceb03f9" />


### 👥 고객 API 테스트

| 기능                      | API                               | 응답   | Postman  |
|--------------------------|-----------------------------------|--------|----------|
| 고객 등록                 | POST /customers                   | 201 OK | 🟢 성공 |
| 고객 목록 조회            | GET /customers                    |        |         | 
| 고객 수정                 | PATCH /customers/{customerId}     | 200 OK | 🟢 성공 |
| 고객 삭제                 | DELETE /customers/{customerId}    | 200 OK | 🟢 성공 |
| 고객 상세 정보 조회        | GET /customers/{customerId}       | 200 OK | 🟢 성공 |
| 고객 대용량 업로드         | POST /customers/upload            |        |          | 

* 고객 등록
<img width="918" height="656" alt="image" src="https://github.com/user-attachments/assets/2846f4f7-bdec-4745-a292-2649921255ac" />

* 고객 목록 조회 -- 수정후 테스트 예정

* 고객 수정
<img width="918" height="600" alt="image" src="https://github.com/user-attachments/assets/94885eb8-b305-43bd-9936-7f9967a667ee" />

* 고객 삭제
<img width="913" height="338" alt="image" src="https://github.com/user-attachments/assets/288898fc-d804-41c2-bf7f-b0fcf64c62ec" />

* 고객 상세 정보 조회
<img width="916" height="539" alt="image" src="https://github.com/user-attachments/assets/36077079-0ace-49ba-ae59-570717da9f5d" />

* 고객 대용량 업로드 -- 테스트 예정 

### ☎️ 계약 API 테스트

| 기능                      | API                              | 응답   | Postman  |
|--------------------------|----------------------------------|--------|----------|
| 계약 등록                 | POST /contracts                  |  |  |
| 계약 목록 조회            | GET /contracts                   |  |  |
| 계약 수정                | PATCH /contracts/{contractId}     |  |  |
| 계약 삭제                | DELETE /contracts/{contractId}    |  | |
| 계약용 차량 목록 조회     | GET /contracts/cars               | |  |
| 계약용 고객 목록 조회     | GET /contracts/customers          |     |         |
| 계약용 유저 목록 조회     | GET /contracts/users              |  |  |

### 📒 계약서 API 테스트

| 기능                           | API                                                     | 응답   | Postman|
|--------------------------------|---------------------------------------------------------|--------|------|
| 계약서 업로드 시 계약 목록 조회    | GET /contractDocuments                                  |  |      |
| 계약서 추가 시 계약 목록 조회    | GET /contractDocuments/draft                            |  |      | 
| 계약서 업로드                   | POST /contractDocuments/upload                          | |      |
| 계약서 다운로드                 | GET /contractDocuments/{contractDocumentId}/download    | |      |
