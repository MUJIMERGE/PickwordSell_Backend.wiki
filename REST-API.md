문서 Version : PROTO1
수정일자 : 2023. 07. 27

현재 문서 작성 중입니다.

# /member

기능 : Member 도메인의 CRUD
- 회원 가입
- 회원 로그인
- 회원 조회
- 회원 정보 변경
- 회원 비밀번호 초기화
- 회원 탈퇴

## /

### POST

**https://~~~/member**

기능 : 회원 가입

| Data Type | Data Format |
| --- | --- |
| Request | { <br> 　"memberId":0, <br> 　"memberEmail":"이메일", <br> 　"password":"비밀번호", <br> 　"phoneNumber":"010-0000-0000", <br> 　"regionLarge":"XX시", <br> 　"regionSmall":"XX동" <br>} |
| Response(Success) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":201, <br> 　"memberId":DB 에 저장된 ID <br> } |
| Response(Fail) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":400 <br> } |

## /{memberId}

### GET

**https://~~~/member/{memberId}**

기능 : 회원 조회

| Data Type | Data Format |
| --- | --- |
| Request | 현재 사양에 보내야 할 데이터 없음 |
| Response(Success) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":201, <br> 　"member" : { <br> 　　"memberId":사용자id, <br> 　　"memberEmail":"이메일", <br> 　　"password":"비밀번호", <br> 　　"phoneNumber":"010-0000-0000", <br> 　　"regionLarge":"XX시", <br> 　　"regionSmall":"XX동" <br>　 } <br> }|
| Response(Fail) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":400 <br> } |

### DELETE

**https://~~~/member/{memberId}**

기능 : 회원 탈퇴

| Data Type | Data Format |
| --- | --- |
| Request | 현재 사양에 보내야 할 데이터 없음 |
| Response(Success) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":201, <br> 　"memberId":DB 에 저장된 ID <br> } |
| Response(Fail) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":400 <br> } |

### PUT

**https://~~~/member/{memberId}**

기능 : 회원 정보 변경

| Data Type | Data Format |
| --- | --- |
| Request | { <br> 　"memberId":0, <br> 　"memberEmail":"이메일", <br> 　"password":"비밀번호", <br> 　"phoneNumber":"010-0000-0000", <br> 　"regionLarge":"XX시", <br> 　"regionSmall":"XX동" <br>} |
| Response(Success) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":201, <br> 　"memberId":DB 에 저장된 ID <br> } |
| Response(Fail) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":400 <br> } |

## /login

### POST

**https://~~~/member/login**

기능 : 회원 로그인

| Data Type | Data Format |
| --- | --- |
| Request | { <p> 　"memberEmail":"이메일", <br> 　"password":"data" <br> } |
| Response(Success) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":201, <br> 　"member" : { <br> 　　"memberId":사용자id, <br> 　　"memberEmail":"이메일", <br> 　　"password":"비밀번호", <br> 　　"phoneNumber":"010-0000-0000", <br> 　　"regionLarge":"XX시", <br> 　　"regionSmall":"XX동" <br>　 } <br> }|
| Response(Fail) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":400 <br> } |

## /password

### PATCH

**https://~~~/member/password/{memberId}**

기능 : 회원 비밀번호 초기화

| Data Type | Data Format |
| --- | --- |
| Request | { <p> 　"memberEmail":"이메일", <br> 　"phoneNumber":"data" <br> } |
| Response(Success) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":201, <br> 　"password":"초기화 된 비밀번호" <br> } |
| Response(Fail) | { <br> 　"timestamp":"yyyy-MM-ddTHH:mm:ss.SSSXXX", <br> 　"status":400 <br> } |

# /sellpost

기능 : SellPost 도메인의 CRUD
- 거래글 작성
- 거래글 목록 조회
- 거래글 조회
- 거래글 수정
- 거래글 삭제
- 거래글 상태 변경

## /

### POST

**https://~~~/sellpost**

기능 : 거래글 작성

| Data Type | Data Format |
| --- | --- |
| Request | { <p> "email":"data", <p> } |
| Response(Success) | { <p> "email":"data", <p> } |
| Response(Fail) | { <p> "email":"data", <p> } |

## /?(미정)

### ?(미정)

**https://~~~/sellpost/?(미정)**

기능 : 거래글 목록 조회

| Data Type | Data Format |
| --- | --- |
| Request | { <p> "email":"data", <p> } |
| Response(Success) | { <p> "email":"data", <p> } |
| Response(Fail) | { <p> "email":"data", <p> } |

## /{postId}

### GET

**https://~~~/sellpost/{postId}**

기능 : 거래글 조회

| Data Type | Data Format |
| --- | --- |
| Request | { <p> "email":"data", <p> } |
| Response(Success) | { <p> "email":"data", <p> } |
| Response(Fail) | { <p> "email":"data", <p> } |

### DELETE

**https://~~~/sellpost/{postId}**

기능 : 거래글 삭제

| Data Type | Data Format |
| --- | --- |
| Request | { <p> "email":"data", <p> } |
| Response(Success) | { <p> "email":"data", <p> } |
| Response(Fail) | { <p> "email":"data", <p> } |

### PUT

**https://~~~/sellpost/{postId}**

기능 : 거래글 수정

| Data Type | Data Format |
| --- | --- |
| Request | { <p> "email":"data", <p> } |
| Response(Success) | { <p> "email":"data", <p> } |
| Response(Fail) | { <p> "email":"data", <p> } |

## /state/{postId}

### PATCH

**https://~~~/sellpost/state/{postId}**

기능 : 거래글 상태 변경

| Data Type | Data Format |
| --- | --- |
| Request | { <p> "email":"data", <p> } |
| Response(Success) | { <p> "email":"data", <p> } |
| Response(Fail) | { <p> "email":"data", <p> } |