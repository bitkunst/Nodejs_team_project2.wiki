# Nodejs 3주 프로젝트 작업 일지
_**By [bitkunst](https://github.com/bitkunst) , [hb707](https://github.com/hb707) , [Hongjongnam](https://github.com/Hongjongnam)**_


## 2022.03.21 (1일차)
> 전체 팀 회의 

역할분담 , 라우터 분리 , DB 스키마 기초 작업

<br/><br/>

## 2022.03.22 (2일차)
> bitkunst (재원)

**👌금일 작업 내용👌**
- DB table 생성
- 클라이언트와 서버 webSocket 연결

**☝내일 할 일☝**
- 채팅 화면 html 만들기
- 채팅 기능 구현하기
<br/><br/>

> hb707 (빈)

**👌금일 작업 내용👌**
- Board/notice, qna, main html 작성
- write와 update 페이지는 세 게시판 공동으로 사용할 수 있게 (html은 공유, 라우터는 분리)

**✍작업 중✍**
- board/main/view 페이지의 댓글 html

**☝내일 할 일☝**
- html 끝내기
- notice/list 백엔드, 스크립트 추가
- 백엔드 라우터 분리
<br/><br/>

> HongJongNam (종남)

**👌금일 작업 내용👌**
- user login, profile, join, update html (nunjucks는 아직 사용안함) 뼈대 구성까진 완료
- 팀플 간 깃 활용 토의

**✍작업 중✍**
- html (nunjucks문법 추가해야 함)

**☝내일 할 일☝**
- html 끝내기
- back / front 라우터 분리

**😵발생 이슈😵**
- 시간 부족 이슈

<br/><br/>

## 2022.03.23 (3일차)
> bitkunst (재원)

**👌금일 작업 내용👌**
- 채팅 기능 구현
- 간단한 채팅 html 제작

**☝내일 할 일☝**
- 채팅 화면 만들기 (가능하면 css까지..)
<br/><br/>

> hb707 (빈)

**👌금일 작업 내용👌**
- board/main/view 페이지의 댓글 html 작성 : 근데 이거 나중에 많이 뜯어고쳐야될듯.
- 백엔드 라우터 분리

**✍작업 중✍**
- board/notice/list - ajax, 페이징 구현 스크립트 작성중

**☝내일 할 일☝**
- notice/list 페이지 기능 완성
- notice/list 대충 css 넣어서 화면 구성 확인
- notice/view 페이지 - 가능하면 끝낼 수 있도록
<br/><br/>

> HongJongNam (종남)

**👌금일 작업 내용👌**
- 회원가입 폼체크, 필수입력사항에 대한 코딩 공부
- 라우터 분리

**☝내일 할 일☝**
- jwt토큰 도전

<br/><br/>

## 2022.03.24 (4일차)
> bitkunst (재원)

**👌금일 작업 내용👌**
- 채팅 기능 로직 수정
- 자잘한 오류 수정
- 채팅 html, css 작업

**☝내일 할 일☝**
- 로그인, 채팅 연결하기
<br/><br/>

> hb707 (빈)

**👌금일 작업 내용👌**
- board/notice/list, board/qna/list 페이징 기능 넣어서 1차 완성 : 계속 작업하면서 수정할 예정
- board/write - notice, qna, main 통합해서 사용 가능한 write 페이지 구현
- 접근한 게시판으로 자동으로 selected 된 상태
- 게시판 변경 시 자동으로 해당 게시판의 카테고리 목록으로 변경 : ajax로 처리
- 파일 업로드는 메인게시판 선택시에만 활성화 되도록
- 필수 입력 항목 입력 + 파일 개수 5개 이내일때만 submit버튼 활성화 되도록

**☝내일 할 일☝**
- write - multer, hashtag db, img db 컨트롤

**😵발생 이슈😵**
- qna/list 정렬을 위해 db board테이블에 필드값 하나 더 추가하고싶음 (comment테이블도)
- db 카테고리 테이블에 board_name 필드 추가, 카테고리 필드에 유니크 속성 삭제해도 되는지?
<br/><br/>

> HongJongNam (종남)

**👌금일 작업 내용👌**
- 회원가입 시 DB에 데이터 저장기능 까지 해 놓음 (필수입력사항,아이디 중복체크는 아직)

**☝내일 할 일☝**
- JWT로그인 기능 구현을 최우선 목표로 진행 할 예정

**✍작업 중✍**
- JWT 로그인 기능 구현 중 ( 현재 user/login 에서 아이디와 비밀번호를 넣고 그 아이디와 비밀번호가 DB에 있는 내용과 일치하면 DB의 user정보를 가져오는 것 까지 구현  )

**😵발생 이슈😵**
- 로그인 기능 구현 중인데 현재 단계에서 더 이상 진도가 안 나감

<br/><br/>

## 2022.03.25 (5일차)
> bitkunst (재원)

**👌금일 작업 내용👌**
- 채팅 html, css 작업

**✍작업 중✍**
- 로그인 , 채팅 도킹 작업
<br/><br/>

> hb707 (빈)

**👌금일 작업 내용👌**
- board css 적용
- board/notice/list, view, write 기능 1차 완성

**✍작업 중✍**
- board api - 게시글 정보 가져오기, 게시글 삭제 .. 게시판 상관없이 백서버에서 통합해서 사용할 수 있는 api 작성 중.

**😵발생 이슈😵**
메인게시판에 필요한 기능들 추가하면서 쿼리문 수정 필요함 (이미지, 해시태그 등)
<br/><br/>

> HongJongNam (종남)

**👌금일 작업 내용👌**
- 로그인 auth기능에 대한 공부
- 로그인 auth기능 추가

**☝내일 할 일☝**
- 회원가입 폼체크 / 필수입력사항 공부하기 ( 내일 주말인데요,,,ㅠ^ㅠ by 팀장 )

**✍작업 중✍**
- jwt로그인 auth 마무리함

**😵발생 이슈😵**
- Auth 생각보다 많이 어려워서 시간이 많이 소모 됐음
