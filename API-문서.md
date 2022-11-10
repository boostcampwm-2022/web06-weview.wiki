# 사용자 인증
## Github OAuth
1. 인증
`GET /api/auth?code=d289d11d3`
### Parameter
| 필드명  | 타입     | 설명          |
|-------|---------|--------------|
| code  | string  | 깃허브 인증 코드 |

### Response
| 필드명   | 타입                             | 필수여부      | 설명      | 예시                                                      |
|--------|---------------------------------|------------------|---------|---------------------------------------------------------|
| id   | integer                | true              | 유저 식별자  | 1                                                       |
| username   | string                | true              | 닉네임     | 태훈                                                 |
| email   | string                | true              | 이메일     | email@naver.com                                       |
| avatar_url   | string                | true              | 프로필 url | https://avatars.githubusercontent.com/u/116425537?v=4 |


## [POSTMAN API 문서 바로가기](https://restless-shadow-24869.postman.co/workspace/155a647d-e635-4ce3-ba2f-7067c98d518c/request/11109574-3e4daf90-a0cd-4c2f-80ce-f621b53a1e0c)

- 권한 관련 문의는 issue에 부탁드립니다.



