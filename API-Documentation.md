### API Documentation

## Default URL = http://15.164.78.121

> [API 문서](http://15.164.78.121:8080/swagger-ui.html)

> API 변경사항 히스토리를 기록합니다
> * 날짜
> * 변경내용 / 후보
> * 코멘트

---


Table| ID | colName | deleted | cards
---|:---:|:---:|:---:|:---:|
`col` | 1 | "To Do" | false | List<Card>| `col`
`col` | 2 | "In Progress" | false | List<Card>| `col`
`col` | 3 | "Done" | false | List<Card>| `col`

### 20 / 04 / 13 API 변경 사항

### Token 생성 요청(로그인 같은 기능)

- 메소드 : Post
- API : /api/requestToken

### Card 생성 요청

- 메소드 : Post
- API : /api/cards
- EX) POST http://15.164.78.121/api/cards

Request Body (요청 예시)
```
{
        "colName" : "To Do",
	"row" : 5,
	"title" : "title",
	"contents" : "content",
	"writer" : "mocha"
}
```

Response
```
{
  "responseMessage": "Create data is Success",
  "responseData": {
    "id": 11,
    "row": 5,
    "title": "title",
    "contents": "content",
    "writer": "mocha",
    "deleted": false,
    "writtenTime": "2020-04-13T22:43:45.296"
  }
}
```


### Card 수정 요청

- 메소드 : Put
- API : /api/cards

Request Body (요청 예시)
```
{
        "colName" : "To Do",
	"row" : 5,
	"title" : "changeTitle",
	"contents" : "changeContent",
	"writer" : "alex"
}
```

Response
```
{
    "responseMessage": "Update data is Success",
    "responseData": {
        "id": 3,
        "row": 2,
        "title": "changeTitle",
        "contents": "changeContent",
        "writer": "alex",
        "deleted": false,
        "writtenTime": "2020-04-13T14:22:27.424"
    }
}
```


### Card 이동 요청

- 메소드 : Post
- API : /api/cards/move

Request Body (요청 예시)
```
{
	"originColName" : "To Do",
	"originRow" : 1,
	"destinationColName" : "Done",
	"destinationRow" : "2"
}
```

Response
```
{
    "responseMessage": "Move data is Success",
    "responseData": {
        "id": 1,
        "row": 2,
        "title": "title1",
        "contents": "contents1",
        "writer": "todo3people",
        "deleted": false,
        "writtenTime": "2020-04-13T14:18:49"
    }
}
```


### Card 삭제 요청

- 메소드 : Delete
- API : /api/cards


Request Body (요청 예시)
```
{
	"id" : 1
}
```

Response
```
{
    "responseMessage": "Delete data is Success",
    "responseData": {
        "id": 1,
        "row": 2,
        "title": "title1",
        "contents": "contents1",
        "writer": "todo3people",
        "deleted": true,
        "writtenTime": "2020-04-13T14:18:49"
    }
}
```

### Column별로 Card 데이터 요청

- 메소드 : Get
- API : /api/columns/{columnName}
- columnName example : 1. To Do 2. To_Do

Response
```
{
    "responseMessage": "Column data is Success",
    "responseData": {
        "id": 2,
        "colName": "In Progress",
        "deleted": false,
        "cards": [
            {
                "id": 4,
                "row": 1,
                "title": "title1",
                "contents": "contents1",
                "writer": "todo3people",
                "deleted": false,
                "writtenTime": "2020-04-13T14:18:49"
            }
        ]
    }
}
```

### 20 / 04 / 14 API 변경 사항