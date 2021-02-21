## 생성
### POST /posts
**requestbody**
```json
{
    "email": "hoit1302@ewhain.net",
    "title": "카테고리 MAZZZZY 새로 생성되었는지 post test",
    "content": "day6 💛⛄",
    "categoryName" : "MAZZZZY"
}
```
## 조회
### GET /posts/:id
**requestbody**
```json
{
    "user": {
        "email": "example@gamil.com",
        "name": "홍길동",
        "nickname": "동에번쩍",
        "profileImage": "example.png"
    },
    "title": "예시 제목",
    "content": "예시 내용 💛⛄🙄",
    "likeCount": 0,
    "viewCount": 7,
    "createdAt": "2021-02-20T03:41:58.000+00:00",
    "modifiedAt": "2021-02-20T10:08:15.000+00:00",
    "category": "카테고리 이름",
    "images": null,
    "files": null
}
```
## 수정
### PUT /posts/:id
**requestbody**<br>
email은 유저 확인 용도로, 수정되지 않습니다.
```json
{
    "email": "hoit1302@ewhain.net",
    "title": "수정 test",
    "content": "수정되었습니다. 💛⛄🙄",
    "categoryName": "새로운 카테고리",
    "images": null,
    "files": null
}
```
## 삭제
### DELETE /posts/:id