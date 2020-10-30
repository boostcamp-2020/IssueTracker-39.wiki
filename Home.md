39조 3주 그룹프로젝트
===

### 팀원

- 김영근 [@lacomaco](https://github.com/lacomaco)
- 문석암 [@mon823](https://github.com/mon823)
- 이연정 [@yyjjjj](https://github.com/yyjjjj)
- 이호진 [@EarlyHail](https://github.com/EarlyHail)

<details>
<summary>목차</summary>
<div markdown="1">

**[1.팀 그라운드 룰](##팀-그라운드-룰-만들기)**
**[2.개발 환경 설정](##개발-환경-설정)**
**[3.GitHub 사용 규칙](##GitHub-사용-규칙)**
**[4.기술 스택](##기술스택)**


</div>
</details>

## Github 주소
[GitHub](https://github.com/boostcamp-2020/IssueTracker-39)

<a name="팀-그라운드-룰-만들기"/>
## 팀 그라운드 룰 만들기
### 미팅 방법
- zoom
    - 슬랙과 함께 빠른 피드백 지향

### 지각
- 팀채널에 대한 추가 체크인
    - 플러그인 및 간단한 이모지 활용
    
### 활동
- 스크럼
    - 줌으로 대부분 진행하기 때문에, 저녁에 무엇을 했는지에 대해 간단한 설명
    - 어제 날린 PR에 대한 이야기
    - 오늘 해야할일 정리

- 주간 계획
    - 월 : 기획, 개발
    - 화, 수 : 개발
    - 목 : 개발, 통합 (master)
    - 금 : 오류 수정

### 코딩 컨벤션
- eslint, prettier를 활용한 코딩 컨벤션
- 파일, 폴더 이름 컨벤션
    - 폴더 이름 : Upper 카멜 케이스
    - 파일 이름 : 카멜케이스



## 개발 환경 설정

### GitHub 사용 규칙
- 브랜치 전략
    - fork 후 개인 저장소에 기능에 따른 브랜치 생성
    - 기능 구현 후 upstream의 dev branch에 PR
    - 배포 가능한 코드는 dev --> master로 PR

- PR merge의 기준은 코드리뷰 여부이다.  
  모든 코드 리뷰가 완료되면 merge 합니다.


### commit 규칙
**제목**
- Form: [커밋헤더] [이슈번호] 요약 자세한설명
- 커밋 헤더 규칙
    - NEW
    - ADD
        - 함수가 추가되었을 경우
    - FIX
        - 기능이 수정되었을 경우
    - REFACTOR
        - 기능 작동에 변동이 없는경우
    - DELETE
        - 기능을 삭제하는 경우
    - TEST
        - 테스를 위한 코드일 경우
    - DOCS
        - 문서에 대한 수정 및 추가가 있을 경우
    - FEAT
        - feature 구현이 완료되었을 경우
    - CHORE
        - 빌드 업무 수정, 패키지 매니저 설정 변경 등
- 이슈번호
    
**본문**
- 줄바꿈은 수동으로
- how 보단 why



### Project 사용 규칙
- Project board 관리
   - ToDo
   - Doing
       - 기능 구현 및 테스팅 까지 진행
   - Done
       - 기능 완성, 코드리뷰 진행 중
   - Accepted
       - 기능 반영, 코드리뷰 완료 및 merge된 상태
   
- 배포는 master branch


## 기술스택
### BackEnd
- Database
    - Sequelize ORM 사용
    - mysql 5.7.32
- 로그인
    - Passport 사용
    - jwt 인증 사용
    - OAuth : Github 로그인
    - 로컬 로그인
### FrontEnd
- React framework 기반
- CRA 없이 React 환경을 설정한다.
- 함수형 컴포넌트를 사용한다.
- React Hooks를 사용한다.
- React-Router를 이용한 routing
- 상태 관리
    - Context API
    - useState
    - useReducer
        - reducer는 순수 함수여야 한다.
- styled component라이브러리를 사용한다.
- pipe와 compose기법은 사용하고 싶으면!
- debounce와 throttle을 활용한다.
- useReducer 부분 또는 view component를 Jest를 활용해서 컴포넌트 단위에 대한 테스트를 진행.
- Container Presenter 구조를 따른다.

## 배포
- 배포는 zoom 화면공유를 통해 다 같이
- 젠킨스를 사용하여 배포를 해본다!

