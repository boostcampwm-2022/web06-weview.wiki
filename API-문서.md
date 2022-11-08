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
| username   | string                | true              | 닉네임     | taehoon                                                 |
| email   | string                | true              | 이메일     | "email.naver.com"                                       |
| avatar_url   | string                | true              | 프로필 url | "https://avatars.githubusercontent.com/u/116425537?v=4" |






