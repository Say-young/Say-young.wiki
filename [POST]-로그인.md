## [POST] 로그인

<br>
<br>

![login](https://user-images.githubusercontent.com/55133871/119235146-fb7b7900-bb6b-11eb-9dc7-5f9127dcb521.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /user | 로그인(최초 로그인 시 회원가입 후 UserId 반환) |



<br>
<br>



### Request Header

```
{
 "Content-Type": "application/json"
}
```


<br>
<br>




### Request Body

```javascript
{
    "id" : INT
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* id : 카카오 소셜 아이디


<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "로그인 성공"
    "data": 1
}
```
- data : user의 고유 id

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