## 프로젝트 와이어프레임
[와이어프레임](https://www.figma.com/file/5gtPAFhvtHqMjumQz7POrP/book_review_project?node-id=0%3A1)

## API 명세서
- 로그인 => /api/auth

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|유저 로그인|/login|post| - | ```{email: string, password: string}``` |Code: 200 </br>```{success: true, message: string, userInfo: {id: number, nickname: string}}```|```{success: false, message: string}```|
|유저 로그아웃|/logout|get| - | - |```{success: true, message: string}```|```{success: false, message: string}```|
|닉네임 중복 확인|/check?nickname=닉네임|get|작성한 닉네임| - |```{success: true, message: string}```|```{success: false, message: string}```|
|이메일 인증|/check?email=이메일|get|작성한 이메일| - |```{success: true, message: string, code: 인증코드}```|```{success: false, message: string}```|
|회원가입|/register|post| - |```{nickname: string, email: string, password: string}```|```{success: true, message: string, userInfo: {id: number, nickname: string}}```|```{success: false, message: string}```|

- 메인 페이지 => /api/mainPage

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|메인페이지|/all|get| - | - |```{success: true, message: string, categories: [{id: 1, category: '게임'}, ...], rating: [{책정보}, {책정보},...], likeCount: [{책정보}, {책정보},...], newBook: [{책정보}, {책정보},...]```|```{success: false, message: string}```|
|책 검색|/search?title=제목&view=한페이지 책 갯수&page=페이지번호&sortMethod=1~4|get|title에는 검색 단어가 들어간다, view에는 20개씩 보여줄지 10개씩 보여줄 지가 들어간다. sortMethod에는 정렬 방법이 들어간다| - |```{success: true, message: string, books: [{책정보}, {책정보},...], maxPage: number}```|```{success: false, message: string}```|
|찜하기|/like/:bookId|get|찜하고자 하는 책의 id| - |```{success: true, message: string}```|```{success: false, message: string}```|

- 카테고리별 책 목록 페이지 => /api/category/:categoryId

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|카테고리 클릭| - |get|카테고리별 id 값을 param으로 전달해준다| - |```{success: true, message: string, books: [{책정보}, {책정보},...], maxPage: number}```|```{success: false, message: string}```|
|책 정렬방법|?sortMethod=1~4|get|기본순, 신작순, ...| - |```{success: true, message: string, books: [{책정보}, {책정보},...], maxPage: number}```|```{success: false, message: string}```|
|페이지네이션|?sortMethod=1~4&page=페이지번호&view=한페이지 책 개수|get|sortMethod분류 방법과 pageNumb 해당 분류 방법의 페이지 번호| - |```{success: true, message: string, books: [{책정보}, {책정보},...], maxPage: number}```|```{success: false, message: string}```|
|카테고리별 책 검색|?title=제목|get| - | - |```{success: true, message: string, books: [{책정보}, {책정보},...], maxPage: number}```|```{success: false, message: string}```|


- 책정보 상세 페이지 => /api/bookInfo

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|책 상세페이지|/:bookId|get|상세보기 책의 id| - |```{success: true, message: string, book: {책 정보}, bookComments: [{댓글정보}, {댓글정보}, ...], maxComment: number}```|```{success: false, message: string}```|
|댓글 작성|/:bookId/comment|post| - |```{commentTitle: string, commentText: string, bookRating: number}```|```{success: true, message: string, bookComment: {댓글정보}}```|```{success: false, message: string}```|
|댓글 수정 요청|/:bookId/comment/:commentId|get| - | - |```{success: true, message: string, bookComment: {댓글정보}```|```{success: false, message: string}```|
|댓글 수정|/:bookId/comment/:commentId|patch| - | ```{commentTitle: string, commentText: string, bookRating: number}```|```{success: true, message: string, bookComment: {댓글정보}}```|```{success: false, message: string}```|
|댓글 삭제|/:bookId/comment/:commentId|delete| - | - |```{success: true, message: string}```|```{success: false, message: string}```|

- 도서 리뷰 메인 페이지 => /api/bookReview/main

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|리뷰 메인페이지|/all|get| - | - |```{success: true, message: string, reviews: [{리뷰정보}, {리뷰정보}...], maxPage: number}```|```{success: false, message: string}```|
|리뷰 정렬방법|?sortMethod=1~4|get|최신순, 댓글순, ...| - |```{success: true, message: string, reviews: [{리뷰정보}, {리뷰정보},...], maxPage: number}```|```{success: false, message: string}```|
|리뷰 페이지네이션|?sortMethod=1~4&pageNum=페이지번호|get|sortMethod분류 방법과 pageNumb 해당 분류 방법의 페이지 번호| - |```{success: true, message: string, books: [{라뷰정보}, {리뷰정보},...], maxPage: number}```|```{success: false, message: string}```|

- 유저 도서 리뷰 상세 페이지 => /api/bookReviewInfo/user

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|리뷰 상세페이지|/:bookReviewId|get| - | - |```{success: true, message: string, review: {리뷰정보}, reviewComments: [{부모리뷰: {자식리뷰}}, {부모리뷰: {자식리뷰}}...]}```|```{success: false, message: string}```|
|리뷰추천|/:bookReviewId/recommend|get| - | - |```{success: true, message: string}```|```{success: false, message: string}```|
|리뷰댓글 작성|/:bookReviewId/comment|post| - |```{commentText: string, secretState: boolean}```|```{success: true, message: string, reviewComment: {부모리뷰: {자식리뷰}}}```|```{success: false, message: string}```|
|리뷰댓글 수정요청|/:bookReviewId/comment/:reviewCommentId|get| - | - |```{success: true, message: string, reviewComment: {부모리뷰: {자식리뷰}}}```|```{success: false, message: string}```|
|리뷰댓글 수정|/:bookReviewId/comment/:reviewCommentId|patch| - |```{commentText: string, secretState: boolean}```|```{success: true, message: string, reviewComment: {부모리뷰: {자식리뷰}}}```|```{success: false, message: string}```|
|리뷰댓글 삭제|/:bookReviewId/comment/:reviewCommentId|delete| - | - |```{success: true, message: string}```|```{success: false, message: string}```|

- 작성자 도서 리뷰 상세 페이지 => /api/bookReviewInfo/writer

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|리뷰작성| - |post| - |```{bookImg: 이미지파일, bookTitle: string, bookName: string, bookCategory: string, bookAuthor: string, bookRate: number, bookRecommend: string, reviewText: string}```|```{success: true, message: string, review: {리뷰정보}}```|```{success: false, message: string}```|
|리뷰수정 요청|/:bookReviewId|get| - | - |```{success: true, message: string, review: {리뷰내용}}```|```{success: false, message: string}```|
|리뷰수정|/:bookReviewId|patch| - |```{bookImg: 이미지파일, bookTitle: string, bookName: string, bookCategory: string, bookAuthor: string, bookRate: number, bookRecommend: string, reviewText: string}```|```{success: true, message: string, review: {리뷰내용}}```|```{success: false, message: string}```|
|리뷰삭제|/:bookReviewId|delete| - | - |```{success: true, message: string}```|```{success: false, message: string}```|

- 마이 페이지 => /api/myInfo/:userId

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|마이페이지 접속| - |get|userId를 통해 요청| - |```{success: true, message: string, chatRooms: [{채팅룸정보}, {채팅룸정보}...], bookLikes: [{찜한책정보}, {찜한책정보}...], bookReviews: [{작성리뷰정보}, {작성리뷰정보}...]}```|```{success: false, message: string}```|
|채팅룸 나가기|/chatRoom/:chatRoomId|delete| - | - |```{success: true, message: string}```|```{success: false, message: string}```|
|찜하기 취소|/bookLikes/:bookLikeId|delete| - | - |```{success: true, message: string}```|```{success: false, message: string}```|

- 실시간 채팅 메인페이지 => /api/liveChat

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|메인페이지| - |get| - | - |```{success: true, message: string, chatRooms: [{채팅룸정보}, {채팅룸정보}...], maxPage: number}```|```{success: false, message: string}```|
|채팅방만들기|/chatRoom|post| - |```{roomTitle: string, roomTopic: string, public: boolean, totalPerson: number}```|```{success: true, message: string, chatRoom: {채팅룸정보}}```|```{success: false, message: string}```|
|채팅방수정 요청|/chatRoom/:chatRoomId|get| - | - |```{success: true, message: string, chatRoom: {채팅룸정보}}```|```{success: false, message: string}```|
|채팅방수정|/chatRoom/:chatRoomId|patch| - |```{roomTitle: string, roomTopic: string, public: boolean, totalPerson: number}```|```{success: true, message: string, chatRoom: {채팅룸정보}}```|```{success: false, message: string}```|
|채팅방삭제|/chatRoom/:chatRoomId|delete| - | - |```{success: true, message: string}```|```{success: false, message: string}```|

- 채팅방(아직 실시간 채팅은 정확하게 어떤식으로 구현할지 모르겠음) => /api/chatRoom/:chatRoomId

|occasion|url|Method|Param|Body|Success Response|Error Response|
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|채팅방입장|?password=숫자|get| - | - |```{success: true, message: string, chatTexts: [{채팅기록}, {채팅기록}...]}```|```{success: false, message: string}```|
|채팅전송|/message/text|post| - |```{text: string}```|```{success: true, message: string}```|```{success: false, message: string}```|
|이미지, gif전송|/message/image|post| - |```{file: 이미지파일}```|```{success: true, message: string}```|```{success: false, message: string}```|
|채팅삭제|/message/:chatId|delete| - | - |```{success: true, message: string}```|```{success: false, message: string}```|

