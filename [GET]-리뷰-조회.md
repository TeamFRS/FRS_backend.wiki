
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | GET | /api/review/view/{고유번호} | 리뷰 조회|

### 요청 예시
```
{baseURL}/api/review/view/{고유번호} 
```

### 요청 바디
```
```
### 성공(예시)
```
{
    "review_name":"test1",
    "member_id":0,
    "review_clean":5,
    "review_nice":5,
    "review_taste":5,
    "review_score":5,
    "review_content":"테스트 데이터 입니다",
    "review_image":null,
    "review_time": null,
    "review_menu":"testdata"
}
```
### 실패
```
{
}
```


