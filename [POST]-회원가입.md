## **[POST] 회원가입**
> | 메소드 | 경로 | 짧은 설명 |
> |:--------|:--------:|--------:|
> | POST | /api/member/register | 회원가입 |

### 요청 예시
```
{baseURL}/api/member/register 
```


### 요청 바디
| key | 설명 | 타입 | 비고 |
|:--------|:--------:|--------:|--------:|
| user_id | 아이디 | String | |
| user_pw | 비밀번호 | String | |
| user_address | 주소 | String | |
| user_name | 닉네임 | String | |
| user_store | 찜한 가게 | String | |
| user_image | 학생증 | Image | |
| user_grade | 신뢰도 | Int | |
| emailAuth | 인증 여부 | Boolean | |

### 성공
```
{
    " 회원가입 성공"
}
```
### 실패
* 디비에 유저 있는 경우
```
{
     "이미 존재하는 회원입니다"
}
```

