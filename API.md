## 목차

- **[API 기본 URL](#API-기본-URL)**

- **[Auth](#Auth)**

- **[ISSUE APIs](#ISSUE-APIs)**

- **[Comment APIs](#Comment-APIs)**

- **[Label APIs](#Label-APIs)**

- **[Milestone APIs](#Milestone-APIs)**

- **[Assignee APIs](#Assignee-APIs)**

## API 기본 URL

### /api/

## Auth
### /auth/
- 로그인을 위한 API
- passport 검증 X 토큰 발급

| URL     | Method | Description   |
| ------- | ------ | ------------- |
| /login  | POST   | 로컬 로그인   |
| /github | GET    | Github 로그인 |

## ISSUE APIs

### /issue/

| URL           | Method | Description                                      |
| ------------- | ------ | ------------------------------------------------ |
| /list         | GET    | 전체 리스트 받아오기(Content 제외)               |
| /:idx         | GET    | 1개의 issue 받아오기                             |
| /title/:idx   | PUT    | idx로 issue title 수정                           |
| /content/:idx | PUT    | idx로 issue content 수정                         |
| /             | POST   | 새로운 issue 생성                                |
| /open         | PUT    | issue idx들을 이용, issue의 상태를 Open으로 변경 |
| /closed       | PUT    | issue idx들을 이용, issue의 상태를 Open으로 변경 |
| /image        | POST   | 이미지 추가                                      |

- ### `/list`
    <details>
    <summary> <b>response</b> </summary> 

    ```javascript
    [
        {
            "idx": 1,
            "title": "title1",
            "createdTime": "2020-11-02T09:28:04.000Z",
            "closedTime": null,
            "status": true,
            "authorUser": {
                "idx": 1,
                "userId": "test"
            },
            "assigneeUser": [
                {
                    "idx": 1,
                    "userId": "test",
                    "assignees": {
                        "issueIdx": 1,
                        "userIdx": 1
                    }
                }
            ],
            "labels": [
                {
                    "idx": 1,
                    "title": "backend",
                    "color": "green",
                    "description": "백앤드 태그입니다.",
                    "issueLabel": {
                        "issueIdx": 1,
                        "labelIdx": 1
                    }
                },
                {
                    "idx": 2,
                    "title": "frontend",
                    "color": "blue",
                    "description": "프론트앤드 테그입니다.",
                    "issueLabel": {
                        "issueIdx": 1,
                        "labelIdx": 2
                    }
                },
                {
                    "idx": 3,
                    "title": "important",
                    "color": "red",
                    "description": "중요합니다.",
                    "issueLabel": {
                        "issueIdx": 1,
                        "labelIdx": 3
                    }
                },
                {
                    "idx": 4,
                    "title": "error",
                    "color": "lime",
                    "description": "에러입니다.",
                    "issueLabel": {
                        "issueIdx": 1,
                        "labelIdx": 4
                    }
                }
            ],
            "milestone": {
                "idx": 1,
                "title": "milestone1",
                "description": "description1",
                "dueDate": "2020-11-02T09:28:04.000Z"
            }
        },
        ...
    ]
    ```
    
    </details>


- ### `/:idx`

    <details>
        <summary> <b>response</b></summary>

    ```javascript
    {
        "idx": 1,
        "title": "title1",
        "content": "content1",
        "createdTime": "2020-10-17T09:52:39.000Z",
        "closedTime": null,
        "status": true,
        "author": 1,
        "milestoneIdx": 1,
        "authorUser": {
            "idx": 1,
            "userId": "test"
        },
        "assigneeUser": [
            {
                "idx": 1,
                "userId": "test",
                "assignees": {
                    "issueIdx": 1,
                    "userIdx": 1
                }
            }
        ],
        "milestone": {
            "idx": 1,
            "title": "milestone1",
            "description": "description1",
            "dueDate": "2020-10-27T09:52:39.000Z"
        },
        "labels": [
            {
                "idx": 1,
                "title": "backend",
                "color": "green",
                "description": "백앤드 태그입니다.",
                "issueLabel": {
                    "issueIdx": 1,
                    "labelIdx": 1
                }
            },
            {
                "idx": 2,
                "title": "frontend",
                "color": "blue",
                "description": "프론트앤드 테그입니다.",
                "issueLabel": {
                    "issueIdx": 1,
                    "labelIdx": 2
                }
            },
            {
                "idx": 3,
                "title": "important",
                "color": "red",
                "description": "중요합니다.",
                "issueLabel": {
                    "issueIdx": 1,
                    "labelIdx": 3
                }
            },
            {
                "idx": 4,
                "title": "error",
                "color": "lime",
                "description": "에러입니다.",
                "issueLabel": {
                    "issueIdx": 1,
                    "labelIdx": 4
                }
            }
        ]
    }
    ```
    
    </details>

- ### `/title/:idx` 

    <details>
        <summary><b>세부사항</b></summary>
        
    - response
    ```javascript
      ture
    ```
    - request body

    ```javascript
    {
        "title":"타이틀"
    }
    ```
    
    </details>
    
- ### `/content/:idx` 

    <details>
        <summary><b>세부사항</b></summary>
        
    - response
    ```javascript
    ture
    ```
    - request body

    ```javascript
    {
        "content":"본문"
    }
    ```
    </details>

- ### `/open`

    <details>
        <summary><b>세부사항</b></summary>
        
    - response
        `true`
    - request
        ```javascript
        [
            1,2,3...
        ]
        (idx 값)
        ```

    </details>
    


- ### `/closed`

    <details>
        <summary><b>세부사항</b></summary>
        
    - response
        `true`
    - request
        ```javascript
        [
            1,2,3...
        ]
        (idx 값)
        ```
    
    </details>
    

- ### `[POST] /image`
    <details>
        <summary><b>세부사항</b></summary>

  - request

    ```javascript
    // multipart-form-data 형식이어야합니다.
    image:file
    ```

  - response

    ```javascript
    {
      "filename": "[!baP4YQkXVsVW233kvpngLinsEm8=1605083590917]"
    }
    ```
    
    </details>
    <br/>

## Comment APIs

### /comment/

| URL                   | Method | Description                     |
| --------------------- | ------ | ------------------------------- |
| /list/:issueIdx       | GET    | issue의 comment 리스트 받아오기 |
| /list/author/:userIdx | GET    | 유저별 comment 리스트 받아오기  |
| /                     | POST   | 새로운 comment 생성             |
| /:idx                 | PUT    | comment 수정                    |

- ### `/list:issueIdx`

    <details>
        <summary><b>response</b></summary> 

    ```javascript
    [
      {
        "idx": 3,
        "content": "댓글 3등",
        "createdTime": "2020-10-01T09:52:39.000Z",
        "user": {
          "userId": "test"
        }
      },
      {
        "idx": 10,
        "content": "댓글 10등",
        "createdTime": "2020-10-01T09:52:39.000Z",
        "user": {
          "userId": "boost"
        }
      }
    ]
    ```
    
    </details>

- ### `/`

    <details>
        <summary><b>세부사항</b></summary> 
        
    - response
    
    `true`
    - request body
    
    ```javascript
    {
      "authorIdx": "작성자 Idx",
      "issueIdx": "작성중인 Issue Idx",
      "content": "본문"
    }
    ```
    </details>
    

- ### `/:idx` 

    <details>
        <summary><b>세부사항</b></summary> 
        
    - reponse

      ```
      `true`
      ```

    - request
      ```json
      {"content": "본문"}
      ```
    </details>

## Author APIs

### /author/

| URL   | Method | Description            |
| ----- | ------ | ---------------------- |
| /list | GET    | Author 리스트 받아오기 |

- ### `/list`
    <details>
    <summary><b>response</b></summary>

    ```
    [
        {"userId": "boost"},
        {"userId": "camp@connect.com"},
        {"userId": "test"}
    ]
    ```

    </details>

## Label APIs

### /label/

| URL   | Method | Description           |
| ----- | ------ | --------------------- |
| /list | GET    | Label 리스트 받아오기 |
| /     | POST   | Label 추가            |
| /:idx | PUT    | Label 수정            |
| /:idx | DELETE | Label 삭제            |

- ### `/list`

    <details>
        <summary><b>response</b></summary>

    ```javascript    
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

    </details>
    
    
- ### `[POST]/`

    <details>
        <summary><b>세부사항</b></summary>
        
    - request
    ```json
    {
      "title": string,
      "description": string,
      "color": string
    }
    ```
    - response 
    ```json
    {
      "result": true
    }
    ```
    </details>
    
- ### `[PUT]/:idx`

    <details>
    <summary><b>세부사항</b></summary>
        
    - request
    ```json
    {
      "title": string,
      "description": string,
      "color": string
    }
    ```
    - response
  
    ```json
    {
      "result": true
    }
    ```
    
    </details>

- ### `[DELETE]/:idx`
  
    <details>
        <summary><b>세부사항</b></summary>
    - request 
    
    ```javascript
    //no body needed
    ```
    - response
    
    ```json
    {
      "result": true
    }
    ```
    </details>

## Milestone APIs

### /milestone/

| URL    | Method | Description               |
| ------ | ------ | ------------------------- |
| /list  | GET    | Milestone 리스트 받아오기 |
| /      | POST   | Milestone 추가            |
| /:idx  | PUT    | Milestone 수정            |
| /:idx  | DELETE | Milestone 삭제            |
| /close | PUT    | 마일스톤 닫음             |

- ### `[PUT]/close`
    <details>
    <summary><b>request</b></summary>
        
    ```javascript
    {
        "id": number
    }
    ```
    
    </details>

    <details>
        <summary><b>response</b></summary>
        
    ```javascript
    {
      "closedMilestone": [1]
    }
    ```
    
    </details>

- ### `[PUT] /:idx`
    <details>
        <summary><b>request</b></summary>
        
    ```javascript
    {
      "title": string,
      "description": string,
      "dueDate": dateFormat
    }
    ```
    
    </details>

    <details>
        <summary><b>response</b></summary>
        
    ```javascript
    {
        "updatedMilestone": [1]
    }
    ```
        
    </details>

- ### `[DELETE] /:idx`
    <details>
        <summary><b>request</b></summary>
        
    ```javascript
        no body
    ```
    
    </details>

    <details>
        <summary><b>response</b></summary>
        
    ```javascript
    {
      "deletedMilestone": 1
    }
    ```
    
    </details>

- ### `/list/`
    <details>
        <summary><b>response</b></summary>
        
    ```javascript
    [
        {
            "idx": 1,
            "title": "milestone1",
            "description": "description1",
            "dueDate": "2020-11-02T09:28:04.000Z",
            "opened":true,
            "openedIssues":4,
            "closedIssues":2
        },
        {
            "idx": 2,
            "title": "milestone2",
            "description": "description2",
            "dueDate": "2020-11-02T09:28:04.000Z",
            "opened":true,
            "openedIssues":4,
            "closedIssues":2
        }
    ]
    ```
    
    </details>

- ### `[POST] / `
    <details>
        <summary><b>request</b></summary>
        
    ```javascript
    {
      "title":string,
      "date":dateFormat[optional],
      "description":string[optional]
    }
    ```
    
    </details>

    <details>
        <summary><b>response</b></summary>
        
    ```javascript
    {
      "newMilestone": {
        "opened": true,
        "idx": 4,
        "title": "milestone3",
        "description": "안녕하세요",
        "dueDate": "2020-11-10T11:50:44.572Z"
      }
    }
    ```

    </details>

## Assignee APIs

### /assignee/

| URL   | Method | Description              |
| ----- | ------ | ------------------------ |
| /list | GET    | Assignee 리스트 받아오기 |
| /     | POST   | Assignee 추가            |
| /:idx | PUT    | Assignee 수정            |
| /:idx | DELETE | Assignee 삭제            |

- ### `/List`
  
    <details>
        <summary><b>response</b></summary>
        
    ```javascript
    [
        {
            "idx": 2,
            "userId": "boost"
        },
        ...
    ]
    ```
    
    </details>

