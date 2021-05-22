## [GET] 등록 현황 조회

<br>
<br>

![get](https://user-images.githubusercontent.com/55133871/119235142-fa4a4c00-bb6b-11eb-998b-3034f26264dd.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  GET | /kid/:UserId | 사용자별 등록 현황 조회 |

<br>
<br>

### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :UserId | 로그인 시 부여 받은 user의 고유 id | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "전체 아이 목록 조회 성공",
    "data": {
        "child": [
            {
                "bankAccount": "국민 **1237 개인",
                "childHouseName": "OO어린이집",
                "childName": "아이이름",
                "gender": "여",
                "age": 7
            },
            {
                "bankAccount": "국민 **1237 개인",
                "childHouseName": "OO어린이집",
                "childName": "아이이름",
                "gender": "여",
                "age": 7
            }
        ],
        "cost": 59340,
        "count": 4
    }
}
```
* 변수명은 말씀해주신대로 맞췄고, child 배열 안에 bankAccount 정보도 넣어서 함께 보내드립니다.

**ㅤ**

<br>

<b> < Fail >

1. 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

2. 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```