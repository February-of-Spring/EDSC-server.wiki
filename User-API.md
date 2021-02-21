## 유저 정보 가져오기
### GET /users/:id
### responseBody
```json
{
    "email": "hoit1302@ewhain.net",
    "name": "박주은",
    "nickname": "hoit1302",
    "phone": "010-11111-1111",
    "profileImage": "example.png"
}
```

## 유저 목록 가져오기
### GET /users
### responseBody
```json
{
    "totalNum": 2,
    "userList": [
        {
            "email": "hoit1302@ewhain.net",
            "name": "박주은",
            "nickname": "hoit1302",
            "phone": "010-11111-1111",
            "profileImage": "example.png"
        },
        {
            "email": "example@gmail.com",
            "name": "김구름",
            "nickname": "구름빵",
            "phone": "010-1234-5678",
            "profileImage": "example2.png"
        }
    ]
}
```
## 유저의 게시물 가져오기
### GET /users/:id/posts
### responseBody
```json
{
    "totalNum": 7,
    "postList": [
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "falling",
            "content": "day6 💛⛄",
            "likeCount": 0,
            "viewCount": 2,
            "createdAt": "2021-02-20T03:31:40.000+00:00",
            "modifiedAt": "2021-02-20T03:31:40.000+00:00",
            "category": "SPRING BOOT",
            "images": null,
            "files": null
        },
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "카테고리 post test",
            "content": "day6 💛⛄",
            "likeCount": 0,
            "viewCount": 0,
            "createdAt": "2021-02-20T03:35:20.000+00:00",
            "modifiedAt": "2021-02-20T03:35:20.000+00:00",
            "category": "cake",
            "images": null,
            "files": null
        },
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "카테고리 REACT post test",
            "content": "day6 💛⛄",
            "likeCount": 0,
            "viewCount": 0,
            "createdAt": "2021-02-20T03:38:06.000+00:00",
            "modifiedAt": "2021-02-20T03:38:06.000+00:00",
            "category": "REACT",
            "images": null,
            "files": null
        },
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "카테고리 SWIFT post test",
            "content": "day6 💛⛄",
            "likeCount": 0,
            "viewCount": 0,
            "createdAt": "2021-02-20T03:41:31.000+00:00",
            "modifiedAt": "2021-02-20T03:41:31.000+00:00",
            "category": "SWIFT",
            "images": null,
            "files": null
        },
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "카테고리 SWIFT 2번째 post test",
            "content": "day6 💛⛄",
            "likeCount": 0,
            "viewCount": 0,
            "createdAt": "2021-02-20T04:17:30.000+00:00",
            "modifiedAt": "2021-02-20T04:17:30.000+00:00",
            "category": "SWIFT",
            "images": null,
            "files": null
        },
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "카테고리 MAZZZZY 새로 생성되었는지 post test",
            "content": "day6 💛⛄",
            "likeCount": 0,
            "viewCount": 1,
            "createdAt": "2021-02-20T10:05:57.000+00:00",
            "modifiedAt": "2021-02-20T10:05:57.000+00:00",
            "category": "MAZZZZY",
            "images": null,
            "files": null
        },
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "카테고리 jueun 새로 생성되었는지 post test",
            "content": "day6 💛⛄",
            "likeCount": 0,
            "viewCount": 1,
            "createdAt": "2021-02-20T10:16:57.000+00:00",
            "modifiedAt": "2021-02-20T10:16:57.000+00:00",
            "category": "jueun",
            "images": null,
            "files": null
        }
    ]
}
```

## 사용자의 좋아요 게시물 가져오기
### GET /users/:id/likes
### responseBody
```json
{
    "totalNum": 3,
    "postList": [
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "falling",
            "content": "day6 💛⛄",
            "likeCount": 1,
            "viewCount": 3,
            "createdAt": "2021-02-20T03:31:40.000+00:00",
            "modifiedAt": "2021-02-20T03:31:40.000+00:00",
            "category": "SPRING BOOT",
            "images": null,
            "files": null
        },
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "카테고리 REACT post test",
            "content": "day6 💛⛄",
            "likeCount": 2,
            "viewCount": 0,
            "createdAt": "2021-02-20T03:38:06.000+00:00",
            "modifiedAt": "2021-02-20T03:38:06.000+00:00",
            "category": "REACT",
            "images": null,
            "files": null
        },
        {
            "user": {
                "email": "hoit1302@ewhain.net",
                "name": "박주은",
                "nickname": "hoit1302",
                "profileImage": "example.png"
            },
            "title": "카테고리 SWIFT post test",
            "content": "day6 💛⛄",
            "likeCount": 1,
            "viewCount": 0,
            "createdAt": "2021-02-20T03:41:31.000+00:00",
            "modifiedAt": "2021-02-20T03:41:31.000+00:00",
            "category": "SWIFT",
            "images": null,
            "files": null
        }
    ]
}
```