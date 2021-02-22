😅 현재 isPublic은 작동하지 않습니다. error는 나지 않는데, boolean 형 다루는 걸 찾아봐야 할 것 같습니다.<br>
## 댓글 생성하기
### POST /posts/:post_id/comments/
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
```json
{
    "content": "LGTM ✨🎁🎨 test",
    "isPublic": 1
}
```