| 메소드 | 경로           | 설명         |
| ------ | -------------- | ------------ |
| POST | /api/users/| 사용자 회원가입 |

## 요청 헤더
```json
Content-Type: application/json
```

## 요청 바디

| key        | 설명            | 타입     | 비고     |
| ---------- | --------------- | -------- | -------- |
| `id`       | 사용자 아이디   | `String` | Not Null |
| `name`     | 사용자 이름     | `String` | Not Null |
| `password` | 사용자 비밀번호 | `String` | Not Null |

## 응답 바디

| key      | 설명         | 타입     | 비고 |
| -------- | ------------ | -------- | ---- |
| `status` | 상태 코드    | `Number` |      |
| `id` | 유저 아이디    | `String` |      |
| `token`  | jsonwebtoken | `String` |      |

### 성공

```json
{
  "status" : 200,
  "data" : {
    "id" : "lxeso",
    "token" : "" 
  }
}
```

### 실패

- 아이디 중복

  ```json
  {
  	"status" : 400,
  	"message" : "User already exists"
  
  }
  ```

- 서버 에러

  ```json
  {
      "status": 500,
      "message": "서버 오류"
  }
  ```

 
