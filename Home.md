## 프로젝트 와이어프레임
[와이어프레임](https://www.figma.com/file/5gtPAFhvtHqMjumQz7POrP/book_review_project?node-id=0%3A1)

## API 명세서
- 로그인 => /api/auth

|occation|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|유저 로그인|/login|post| - | ```{email: string, password: string}``` |Code: 200 </br>```{success: true, message: string}```|```{success: false, message: string}```|
|유저 로그아웃|/logout|get| - | - |```{success: true, message: string}```|```{success: false, message: string}```|
|닉네임 중복 확인|/check?nickname=닉네임|get|작성한 닉네임| - |```{success: true, message: string}```|```{success: false, message: string}```|
|회원가입|/register|post| - |```{nickname: string, email: string, password: string}```|```{success: true, message: string}```|```{success: false, message: string}```|
|이메일 인증|아직 정확한 방법을 모르는 상태이기 때문에 추가 예정|

