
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
    "user_id": "yrsong295@gmail.com",
    "user_pw": "test_pw",
    "user_address": "test_address",
    "user_name": "test_name",
    "user_store": "test_store",
    "user_image": "null",
    "user_grade": 2,
    "emailAuth": false
}
}
```
### 실패
```
{
    
}
```


