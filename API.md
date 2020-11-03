## 목차

- **[API 기본 URL](#API-기본-URL)**

- **[Auth](#Auth)**

- **[ISSUE APIs](#ISSUE-APIs)**

- **[Comment APIs](#Comment-APIs)**

- **[Label APIs](#Label-APIs)**

- **[Milestone APIs](#Milestone-APIs)**

- **[Assignee APIs](#Assignee-APIs)**


## API 기본 URL
- /api/

## Auth
- /auth/
- 로그인을 위한 API
- passport 검증 X 토큰 발급

| URL | Method | Description |
| --- | ------ | ------------|
| /login | POST | 로컬 로그인 |
| /github | GET | Github 로그인 |

## ISSUE APIs
- /issue/

| URL | Method | Description |
| --- | ------ | ------------|
| /list | GET | 전체 리스트 받아오기(Content 제외) |
| /:idx | GET | 1개의 issue 받아오기 |
| /title/:idx | PUT | idx로 issue title 수정 |
| /content/:idx | PUT | idx로 issue content 수정 |
| /:idx | DELETE | idx로 issue 삭제 |
| / | POST   | 새로운 issue 생성 |
| /open | PUT | issue idx들을 이용, issue의 상태를 Open으로 변경 |
| /close | PUT | issue idx들을 이용, issue의 상태를 Open으로 변경 |
| /image | POST | 이미지 추가 |

- `/list`
   - response  
```
[
    {
        "idx": 1,
        "user": {"userId": "test"},
        "title": "title1",
        "createdTime": "2020-10-27T09:52:39.000Z",
        "closedTime": null,
        "status": true,
        "milestone": {
            "title": "milestone1"
        },
        "labels": [
            {
                "title": "backend",
                "color": "green",
                "issueLabel": {
                    "issueIdx": 1,
                    "labelIdx": 1
                }
            },
            {
                "title": "frontend",
                "color": "blue",
                "issueLabel": {
                    "issueIdx": 1,
                    "labelIdx": 2
                }
            },
            {
                "title": "important",
                "color": "red",
                "issueLabel": {
                    "issueIdx": 1,
                    "labelIdx": 3
                }
            },
            {
                "title": "error",
                "color": "lightred",
                "issueLabel": {
                    "issueIdx": 1,
                    "labelIdx": 4
                }
            }
        ]
    },
    ...
]
```
## Comment APIs
- /comment/

| URL | Method | Description |
| --- | ------ | ------------|
| /list/:issueIdx | GET | issue의 comment 리스트 받아오기 |
| /list/author/:userIdx | GET | 유저별 comment 리스트 받아오기 |
| / | POST | 새로운 comment 생성 |
| /:idx | DELETE | comment 삭제 |

## Author APIs
- /author/

| URL | Method | Description |
| --- | ------ | ------------|
| /list | GET | Author 리스트 받아오기 |

- `/list`
   - response
```
[
  {"userId": "boost"},
  {"userId": "camp@connect.com"},
  {"userId": "test"}
]
```

## Label APIs
- /label/

| URL | Method | Description |
| --- | ------ | ------------|
| /list | GET | Label 리스트 받아오기 |
| / | POST | Label 추가 |
| /:idx | PUT | Label 수정 |
| /:idx | DELETE | Label 삭제 |

- `/list`
  - response
```json
[
    {
        "idx": 1,
        "title": "backend",
        "color": "green",
        "description": "백앤드 태그입니다."
    },
    ...
]
```


## Milestone APIs
- /milestone/

| URL | Method | Description |
| --- | ------ | ------------|
| /list | GET | Milestone 리스트 받아오기 |
| / | POST | Milestone 추가 |
| /:idx | PUT | Milestone 수정 |
| /:idx | DELETE | Milestone 삭제 |

- ```/list/```
   - response
```
[
    {
        "idx": 1,
        "title": "milestone1",
        "description": "description1",
        "dueDate": "2020-11-02T09:28:04.000Z"
    },
    {
        "idx": 2,
        "title": "milestone2",
        "description": "description2",
        "dueDate": "2020-11-02T09:28:04.000Z"
    }
]
```

## Assignee APIs
- /assignee/

| URL | Method | Description |
| --- | ------ | ------------|
| /list | GET | Assignee 리스트 받아오기 |
| / | POST | Assignee 추가 |
| /:idx | PUT | Assignee 수정 |
| /:idx | DELETE | Assignee 삭제 |

- ```/List```
  - response
```json
[
    {
        "idx": 2,
        "userId": "boost"
    },
    ...
]
```
