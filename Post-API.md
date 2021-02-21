## 생성
### POST /posts
**requestbody**
```json
{
    "email": "hoit1302@ewhain.net",
    "title": "react study1",
    "content": "react study~~~",
    "categoryName": "프론트엔드"
}
```
## 조회
### GET /posts/:id
**requestbody**
```json
{
    "id": 16,
    "user": {
        "email": "hoit1302@ewhain.net",
        "name": "박주은",
        "nickname": "hoit1302",
        "profileImage": "example.png"
    },
    "title": "spring boot study1",
    "content": "spring boot study~~~",
    "likeCount": 0,
    "viewCount": 6,
    "createdAt": "2021-02-21T15:29:38.000+00:00",
    "modifiedAt": "2021-02-21T15:29:38.000+00:00",
    "category": {
        "id": 4,
        "name": "백엔드",
        "level": 2,
        "parentCategoryId": 2
    },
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