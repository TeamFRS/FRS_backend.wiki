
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
    "response": "success",
    "message": "성공적으로 인증메일을 보냈습니다.",
    "data": null
}
```
### 실패
```
{
    "response": "error",
    "message": "인증메일을 보내는데 문제가 발생했습니다.",
     exception
}
```


