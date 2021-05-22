## [POST] 안심 귀가 서비스 등록

<br>
<br>

![post](https://user-images.githubusercontent.com/55133871/119235147-fb7b7900-bb6b-11eb-8ead-38b93da30112.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /kid | 아이 + 카드 정보 등록 |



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
    "centerName" : STRING,
    "kidName": STRING,
    "kidGender": STRING,
    "kidAge": INT,
    "cardNum": STRING,
    "cardDate": STRING,
    "cardPassword": STRING",
    "birthDate": STRING,
    "UserId" : INT
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* centerName : 어린이집 이름
* kidName : 아이 이름
* kidGender : 아이 성별
* kidAge : 아이 나이
* cardNum : 카드 번호
* cardDate : 생년월일
* cardPassword : 카드 비밀번호 앞 두 자리
* birthDate : 생년월일
* UserId : 로그인 시 받은 유저의 고유 id


<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "아이 등록 성공"
}
```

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