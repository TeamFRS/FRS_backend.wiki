
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /api/api/member/UserProfile/{실제 유저아이디} | 회원 정보 조회|

### 요청 예시
```
{baseURL}/api/api/member/UserProfile/{실제 유저아이디}
```

### 요청 바디
```
```
### 성공(예시)
```
{
    {
    "id": 0,
    "user_id": "hannah05291@gmail.com",
    "user_pw": "0000",
    "user_address": "asdf",
    "user_name": "hellooo",
    "user_store": "hi",
    "user_image": "null",
    "user_grade": 2,
    "emailAuth": true
}
}
```
### 실패
```
{
    
}
```


