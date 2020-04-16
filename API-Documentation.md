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

# 20/04/16 API 문서 정리

<details markdown="1">
<summary>1. 카드 전체 출력 [GET]</summary>

1. SHOW CARD (카드 전체 출력)

    - Method : GET

    - RequestAPI : http://15.164.78.121/api/cards/show

    - RequestBody : NONE

    - ResponseBody

        ```Json
        {
            "responseMessage": "Show data is Success",
            "responseData": [
                {
                    "id": 1,
                    "colName": "To Do",
                    "categoryName": "todo",
                    "deleted": false,
                    "cards": [
                        {
                            "id": 3,
                            "row": 1,
                            "title": "title3",
                            "contents": "contents3",
                            "writer": "todo3people",
                            "deleted": false,
                            "writtenTime": "2020-04-15T22:22:50"
                        }
                    ]
                },
                {
                    "id": 2,
                    "colName": "In Progress",
                    "categoryName": "doing",
                    "deleted": false,
                    "cards": [
                        {
                            "id": 4,
                            "row": 1,
                            "title": "title1",
                            "contents": "contents1",
                            "writer": "todo3people",
                            "deleted": false,
                            "writtenTime": "2020-04-15T22:22:50"
                        }
                    ]
                },
                {
                    "id": 3,
                    "colName": "Done",
                    "categoryName": "done",
                    "deleted": false,
                    "cards": [
                        {
                            "id": 2,
                            "row": 1,
                            "title": "title2",
                            "contents": "contents2",
                            "writer": "todo3people",
                            "deleted": false,
                            "writtenTime": "2020-04-15T22:22:50"
                        }
                    ]
                }
            ]
        }
        ```

</details>


        
<details markdown="1">
<summary>2. 컬럼 별 출력 [GET]</summary>

2. SHOW COLUMN (컬럼 하나 출력)

    - Method : GET

    - RequestAPI : http://15.164.78.121/api/columns/{columnName}
    - EX) "To Do" column 요청 -> http://15.164.78.121/api/columns/Done

    - RequestBody : NONE

    - ResponseBody

        ```Json
        {
            "responseMessage": "Column data is Success",
            "responseData": {
                "id": 1,
                "colName": "To Do",
                "categoryName": "todo",
                "deleted": false,
                "cards": [
                    {
                        "id": 3,
                        "row": 1,
                        "title": "title3",
                        "contents": "contents3",
                        "writer": "todo3people",
                        "deleted": false,
                        "writtenTime": "2020-04-15T22:22:50"
                    }
                ]
            }
        }
        ```
</details>


<details markdown="1">
<summary>3. 토큰 발급 요청 [POST]</summary>        

3. REQUEST TOKEN (토큰 발급 요청)

    - Method : POST

    - RequestAPI : http://15.164.78.121/api/requestToken

    - RequestBody

        ```Json
        {
        	"userId" : "alexId"
        }
        ```

    - ResponseBody

        ```Json
        {
            "responseMessage": "Login is Success",
            "responseData": "eyJ0eXAiOiJKV1QiLCJhb......(보안상의 이유로 줄임)"
        }
        ```

</details>        


<details markdown="1">
<summary>4. 카드 생성 요청 [POST]</summary>

4. ADD CARD (카드 생성)

    - Method : POST

    - RequestAPI : http://15.164.78.121/api/columns/{columnId}/cards
    - Ex) "To Do" column에 card 추가 -> http://15.164.78.121/api/columns/1/cards

    - RequestBody

        ```Json
        {
            "title" : "title",
            "contents" : "contents"
        }
        ```

    - ResponseBody

        ```Json
        {
            "responseMessage": "Create data is Success",
            "responseData": {
                "id": 14,
                "row": 5,
                "title": "alexTitle",
                "contents": "alexContents",
                "writer": "alex",
                "deleted": false,
                "writtenTime": "2020-04-16T13:16:41.091"
            }
        }
        ```

</details>           


<details markdown="1">
<summary>5. 카드 수정 [PUT]</summary>

5. UPDATE CARD (카드 수정)

    - Method : PUT

    - RequestAPI : http://15.164.78.121/api/columns/{columnId}/cards/{cardId}
    - Ex) "To Do" column의 카드 수정 -> http://15.164.78.121/api/columns/1/cards/2

    - RequestBody

        ```Json
        {
        	"title" : "alexTitleNewChange",
        	"contents" : "alexContentsNewChange"
        }
        ```

    - ResponseBody

        ```json
        {
            "responseMessage": "Update data is Success",
            "responseData": {
                "id": 14,
                "row": 5,
                "title": "alexTitleNewChange",
                "contents": "alexContentsNewChange",
                "writer": "alex",
                "deleted": false,
                "writtenTime": "2020-04-16T13:16:41"
            }
        }
        ```

</details>             


<details markdown="1">
<summary>6. 카드 이동 [PATCH]</summary>

6. MOVE CARD (카드 이동)
    - URL에 옴길 card의 id와 해당 card가 위치한 컬럼의 id를 URL에 넣어 요청
    - Method : PATCH

    - RequestAPI : http://15.164.78.121/api/columns/{columnId}/cards/{cardId}
    - Ex) "Done" column의 카드를 "To Do" column의 2번째로 보내는 요청
    - http://15.164.78.121/api/columns/3/cards/3

    - RequestBody

        ```Json
        {
        	"destinationId" : "1",
        	"destinationRow" : "2"
        }
        ```

    - ResponseBody

        ```Json
        {
            "responseMessage": "Move data is Success",
            "responseData": {
                "id": 14,
                "row": 2,
                "title": "alexTitleNewChange",
                "contents": "alexContentsNewChange",
                "writer": "alex",
                "deleted": false,
                "writtenTime": "2020-04-16T13:16:41"
            }
        }
        ```

</details>             

<details markdown="1">
<summary>7. 카드 삭제 [DELETE]</summary>

7. DELETE CARD (카드 삭제)

    - Method : DELETE

    - RequestAPI : http://15.164.78.121/api/columns/{columnId}/cards/{cardId}
    - Ex) "In Progress" column의 카드 삭제 요청 -> http://15.164.78.121/api/columns/2/cards/3
    - RequestBody : None

    - ResponseBody

        ```Json
        {
            "responseMessage": "Delete data is Success",
            "responseData": {
                "id": 14,
                "row": 0,
                "title": "alexTitleNewChange",
                "contents": "alexContentsNewChange",
                "writer": "alex",
                "deleted": true,
                "writtenTime": "2020-04-16T13:16:41"
            }
        }
        ```

    - 특이사항 : 삭제된 Card의 경우에는 row값을 0으로 해두었습니다.


</details>             
