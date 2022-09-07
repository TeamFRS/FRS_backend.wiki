
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /api/member/send-verify/{실제 유저 아이디} | 인증 이메일 전송|

### 요청 예시
```
{baseURL}/api/member/send-verify/{실제 유저 아이디} 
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


