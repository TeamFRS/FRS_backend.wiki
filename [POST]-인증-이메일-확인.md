
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | {baseURL}/api/member/verify| 인증 이메일 확인|

### 요청 예시
```
{baseURL}/api/member/verify
```

### 요청 바디

| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| key | 인증 키 | String | |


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
    "message": "인증메일을 확인하는데 실패했습니다.",
    "data": null
}
```


