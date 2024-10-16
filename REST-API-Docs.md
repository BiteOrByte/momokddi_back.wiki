# REST API 문서

## 1. API 기본 정보
- **Base URL:** `https://api.example.com/v1`
- **Authentication:** Bearer Token (JWT)

## 2. 엔드포인트

| 메서드 | 엔드포인트     | 설명                | 요청 예시                               |
|--------|----------------|---------------------|----------------------------------------|
| GET    | `/users`       | 사용자 목록 조회     | `GET /users?page=1&limit=5`          |
| POST   | `/users`       | 사용자 생성         | `POST /users`<br>Request Body:<br>{ "name": "John Doe", "email": "john@example.com", "password": "password123" } |


## 3. 요청 및 응답

### 3.1 GET /users
- **Headers:** `Authorization: Bearer {token}`
- **Query Parameters:** `page`, `limit`

#### Example Response (200 OK)
```json
{
  "data": [
    { "id": 1, "name": "John Doe", "email": "john@example.com" },
    { "id": 2, "name": "Jane Doe", "email": "jane@example.com" }
  ]
}
```

#### Error Responses
| 코드   | 설명                   | 예시 메시지                          |
|--------|------------------------|-------------------------------------|
| 401    | 인증 실패             | `{"error": "Unauthorized"}`        |
| 400    | 잘못된 요청           | `{"error": "Bad Request"}`         |

### 3.2 POST /users
- **Headers:** `Content-Type: application/json`, `Authorization: Bearer {token}`
- **Request Body:**
  - `name` (string, required)
  - `email` (string, required)
  - `password` (string, required)

#### Example Response (201 Created)
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com"
}
```

#### Error Responses
| 코드   | 설명                   | 예시 메시지                          |
|--------|------------------------|-------------------------------------|
| 400    | 필수 필드 누락        | `{"error": "Name, email required"}`|
| 409    | 이메일 중복           | `{"error": "Email already exists"}`|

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
