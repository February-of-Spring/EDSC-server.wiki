😅 현재 isPublic은 작동하지 않습니다. error는 나지 않는데, boolean 형 다루는 걸 찾아봐야 할 것 같습니다.<br>
## 댓글 생성하기
### POST /posts/:post_id/comments/
### RequestBody
**댓글일 때**
```json
{
    "email": "hoit1302@ewhain.net",
    "content": "LGTM ✨🎁🎨",
    "isPublic": 0
}
```
**대댓글일 때**
```json
{
    "email": "hoit1302@ewhain.net",
    "content": "LGTM ✨🎁🎨",
    "isPublic": 1,
    "parentId": 1
}
```

## 댓글 수정하기
### PUT /posts/:post_id/comments/:comment_id
### RequestBody
email의 경우, 수정은 불가능하고 사용자의 수정 권한을 확인하기 위해서 받습니다.
```json
{
    "email": "hoit1302@ewhain.net",
    "content": "LGTM ✨🎁🎨 test",
    "isPublic": 1
}
```

## 댓글 삭제하기
### DELETE /posts/:post_id/comments/:comment_id
- devicetoken 으로 권한 확인하기