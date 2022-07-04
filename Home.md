## Http Request Sample

### 리뷰 작성 - 내용+사진+최초 = 포인트 3점
```
POST http://localhost:8080/events
Content-Type: application/json

{
  "type": "REVIEW",
  "action": "ADD",
  "reviewId": "240a0658-dc5f-4878-9381-ebb7b2667776",
  "content": "좋아요!",
  "attachedPhotoIds": [
    "e4d1a64e-a531-46de-88d0-ff0ed70c0bb8",
    "afb0cef2-851d-4a50-bb07-9cc15cbdc332"
  ],
  "userId": "3ede0ef2-92b7-4817-a5f3-0c575361f746",
  "placeId": "2e4baf1c-5acb-4efb-a1af-eddada31b00f"
}
```

### 리뷰 수정 - 내용 변경, 사진 추가
```
POST http://localhost:8080/events
Content-Type: application/json

{
  "type": "REVIEW",
  "action": "MOD",
  "reviewId": "240a0658-dc5f-4878-9381-ebb7b2667776",
  "content": "좋아요!222",
  "attachedPhotoIds": [
    "e4d1a64e-a531-46de-88d0-ff0ed70c0bb8",
    "afb0cef2-851d-4a50-bb07-9cc15cbdc332",
    "e4d1a64e-a531-46de-88d0-ff0ed70c0bb9",
    "afb0cef2-851d-4a50-bb07-9cc15cbdc335"
  ]
}
```

### 리뷰 삭제
```
POST http://localhost:8080/events
Content-Type: application/json

{
  "type": "REVIEW",
  "action": "DELETE",
  "reviewId": "240a0658-dc5f-4878-9381-ebb7b2667776"
}
```

### 포인트 조회
```
GET http://localhost:8080/point?userId=3ede0ef2-92b7-4817-a5f3-0c575361f746
```