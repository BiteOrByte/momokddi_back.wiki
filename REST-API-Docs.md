# REST API 문서

## 1. API 기본 정보
- **Base URL:** `https://jeommechu.com`
- **Authentication:** Bearer Token (JWT)

## 2. 엔드포인트

| 메서드 | 엔드포인트     | 설명                | 요청 예시                               |
|--------|----------------|---------------------|----------------------------------------|
| GET    | `/user`       | 사용자 조회     | `GET /user`          |
| POST   | `/user`       | 사용자 생성         | `POST /user`<br>Request Body:<br>{ "name": "점메추", "email": "asy@kakao.com", "password": "password123" } |
| PUT    | `/user`       | 사용자 닉네임 수정     | `PUT /user`  Request Body : { "name": "점메추" }          |
| DELETE    | `/user`       | 사용자 탈퇴     | `DELETE /user`  Request Body : { "name": "점메추" }          |
| GET    | `/food`       | 음식 조회     | `GET /food`          |

## 3. 요청 및 응답

### 3.1 GET /user
- **Headers:** `Authorization: Bearer {token}`
- **Query Parameters:** 

#### Example Response (200 OK)
```json
{
  "status": 200,
  "data": [
    { "name": "BiteOrByte" }
  ]
}
```

#### Error Responses
| 코드   | 설명                   | 예시 메시지                          |
|--------|------------------------|-------------------------------------|
| 400    | 잘못된 요청           | `{"error": "Bad Request"}`         |
| 401    | 인증 실패             | `{"error": "Unauthorized"}`        |
| 403    | 수행 권한 없음           | `{"error": "Forbidden"}`         |
| 404    | 잘못된 페이지           | `{"error": "Not Found"}`         |
| 500    | 서버 내부 문제 발생           | `{"error": "Server Error"}`         |
| 502    | 게이트웨이 문제 발생           | `{"error": "Bad Gateway"}`         |

### 3.2 POST /user
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer {token}`
- **Request Body:**
  - `name` (string, required)
  - `email` (string, required)
  - `password` (string, required)

#### Example Response (200 ok)
```json
{
  "status": 200,
  "name": "점메추",
  "kakaoId": "asy@kakao.com"
}
```

#### Error Responses
| 코드   | 설명                   | 예시 메시지                          |
|--------|------------------------|-------------------------------------|
| 400    | 필수 필드 누락        | `{"error": "Name, email required"}`|
| 409    | 이메일 중복           | `{"error": "Email already exists"}`|
| 403    | 수행 권한 없음           | `{"error": "Forbidden"}`         |
| 404    | 잘못된 페이지           | `{"error": "Not Found"}`         |
| 500    | 서버 내부 문제 발생           | `{"error": "Server Error"}`         |
| 502    | 게이트웨이 문제 발생           | `{"error": "Bad Gateway"}`         |


### 3.3 PUT /user
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer {token}`
- **Request Body:**
  - `name` (string, required)

#### Example Response (200 OK)
```json
{
  "status": 200,
  "data": [
    { "name": "계속먹는개발자들" }
  ]
}
```

#### Error Responses
| 코드   | 설명                   | 예시 메시지                          |
|--------|------------------------|-------------------------------------|
| 401    | 인증 실패             | `{"error": "Unauthorized"}`        |
| 400    | 잘못된 요청           | `{"error": "Bad Request"}`         |
| 400    | 필수 필드 누락        | `{"error": "Name, email required"}`|
| 403    | 수행 권한 없음           | `{"error": "Forbidden"}`         |
| 404    | 잘못된 페이지           | `{"error": "Not Found"}`         |
| 500    | 서버 내부 문제 발생           | `{"error": "Server Error"}`         |
| 502    | 게이트웨이 문제 발생           | `{"error": "Bad Gateway"}`         |


### 3.4 DELETE /user
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer {token}`
- **Request Body:**
  - `name` (string, required)

#### Example Response (200 OK)
```json
{
  "status": 200,
  "data": [
    {}
  ]
}
```

#### Error Responses
| 코드   | 설명                   | 예시 메시지                          |
|--------|------------------------|-------------------------------------|
| 401    | 인증 실패             | `{"error": "Unauthorized"}`        |
| 400    | 잘못된 요청           | `{"error": "Bad Request"}`         |
| 400    | 필수 필드 누락        | `{"error": "Name, email required"}`|
| 403    | 수행 권한 없음           | `{"error": "Forbidden"}`         |
| 404    | 잘못된 페이지           | `{"error": "Not Found"}`         |
| 500    | 서버 내부 문제 발생           | `{"error": "Server Error"}`         |
| 502    | 게이트웨이 문제 발생           | `{"error": "Bad Gateway"}`         |


### 3.5 GET /food
- **Headers:** `Authorization: Bearer {token}`
- **Query Parameters:** 

#### Example Response (200 OK)
```json
{
  "status": 200,
  "data": [
    { "name": "자장면" }
  ]
}
```

#### Error Responses
| 코드   | 설명                   | 예시 메시지                          |
|--------|------------------------|-------------------------------------|
| 401    | 인증 실패             | `{"error": "Unauthorized"}`        |
| 400    | 잘못된 요청           | `{"error": "Bad Request"}`         |
| 403    | 수행 권한 없음           | `{"error": "Forbidden"}`         |
| 404    | 잘못된 페이지           | `{"error": "Not Found"}`         |
| 500    | 서버 내부 문제 발생           | `{"error": "Server Error"}`         |
| 502    | 게이트웨이 문제 발생           | `{"error": "Bad Gateway"}`         |


## 4. 인증 정보
모든 요청은 Bearer Token을 사용하여 인증됩니다.
- **Headers:** `Authorization: Bearer {token}`

#### Token 요청 예시
```bash
POST /auth/login HTTP/1.1
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```
