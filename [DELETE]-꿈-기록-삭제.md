

| 메소드 | 경로           | 설명         |
| ------ | -------------- | ------------ |
| DELETE | /api/posts/:id | 꿈 기록 삭제 |


## 요청 헤더
```json
{
    "Content-Type": "application/json",
    "x-auth-token" : "{jwt}"
}
```

## 응답 바디

| key             | 설명                      | 타입     | 비고 |
| --------------- | ------------------------- | -------- | ---- |
| `status`        | 상태 코드                 | `Number` |      |
| `message`           | 서버 메세지               | `String` |      |


### 성공

```json
{
	"status": 200,
	"message": "삭제 완료"
}
```

### 실패

- 꿈 기록 부재

  ```json
  {
	"status": 404,
	"message": "해당 포스트가 없습니다."
  }
  ```

- 서버 에러

  ```json
  {
      "status": 500,
      "message": "Server Error"
  }
  ```

 
