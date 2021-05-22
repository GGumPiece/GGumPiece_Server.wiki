| 메소드 | 경로           | 설명         |
| ------ | -------------- | ------------ |
| GET | /api/posts/ | 모든 꿈 기록 조회 |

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
| `_id`           | mongoDB id                | `String` |      |
| `content`       | 꿈 기록 내용              | `String` |      |
| `emoji`         | 이모티콘 이미지 파일 이름 | `String` |      |
| `dreamReadings` | 키워드 꿈 해몽 배열       |          |      |


### 성공

```json
{
    "status": 200,
    "data": {
      "posts": [
          {
              "_id": "60a95df3e2002f7558d46042",
              "content": "엽떡 먹는 꿈을 꿨다",
              "emoji": "ping.png",
              "dreamReadings": []
          },
      	// ...
      ]
    }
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

 
