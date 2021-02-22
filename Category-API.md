## 카테고리 전체 목록 조회하기
### GET /categories
### ResponseBody
원하시는 데이터 구조가 있다면 편하게 말씀해주세요 :>
```json
[
    {
        "id": 1,
        "parent": {
            "id": 1,
            "name": "DSC Ewha Activity",
            "level": 1,
            "postNum": 7,
            "parentCategoryId": 1
        },
        "childNum": 3,
        "child": [
            {
                "id": 4,
                "name": "공지사항",
                "level": 2,
                "postNum": 2,
                "parentCategoryId": 1
            },
            {
                "id": 5,
                "name": "정보공유",
                "level": 2,
                "postNum": 2,
                "parentCategoryId": 1
            },
            {
                "id": 6,
                "name": "자유게시판",
                "level": 2,
                "postNum": 3,
                "parentCategoryId": 1
            }
        ]
    },
    {
        "id": 2,
        "parent": {
            "id": 2,
            "name": "개발 파트별 게시판",
            "level": 1,
            "postNum": 2,
            "parentCategoryId": 2
        },
        "childNum": 2,
        "child": [
            {
                "id": 7,
                "name": "프론트엔드",
                "level": 2,
                "postNum": 1,
                "parentCategoryId": 2
            },
            {
                "id": 8,
                "name": "백엔드",
                "level": 2,
                "postNum": 1,
                "parentCategoryId": 2
            }
        ]
    },
    {
        "id": 3,
        "parent": {
            "id": 3,
            "name": "프로젝트별 게시판",
            "level": 1,
            "postNum": 0,
            "parentCategoryId": 3
        },
        "childNum": 0,
        "child": []
    }
]
```
## 카테고리 생성하기
### POST /category
### RequestBody
**상위 카테고리 생성**<br>
level: 1
```json
{
	"name": "프로젝트팀1",
	"level": 1,
}
```
**하위 카테고리 생성**<br>
level: 2# 
```json
{
	"name": "프로젝트팀1",
	"level": 2,
	"parentId": 3
}
```