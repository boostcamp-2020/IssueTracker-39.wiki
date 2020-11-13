# :pray: 피어세션 Week3

## 참여자 :family: 
### Group 26
- J175 장우영 :person_with_blond_hair:
- J202 차효준 :dog:
<br>

### Group 39
- J151 이연정 :cat:
- J168 이호진 :boy:

## 토의 내용 :fire: 
- 이미지 태그
    - gif 어떻게 처리?
- 드롭다운 모델 관련 구현 
    - DropBox를 컴포넌트로 분리하여 재사용 가능하게 구현
    - Search State와 필터 Handler연동으로 필터 구현

- ContextApi에 대해서
    - 전체적인 사용 flow
    - wrapping(for children), useContext, reducer, action, data state 반영
    - useReducer을 활용해 상태값을 관리하고 ContextApi을 활용해 state를 호출
    - dispatch로 action 활용!

- Custom hook
    - useState를 효과적으로 관리
    - 상태 변경을 직접적으로 하지 않음

- 프론트 테스팅
    - jest 이용
    - msw를 활용해 API 테스트 구현
    - 렌더링은 TEXT를 가진 컴포넌트가 있는지로 TEST

- React Loading 사용한 로딩창
    - 외부 component 활용
    - setTimeout 활용
- BE, FE 폴더 구조
    - BE는 동일하게 Router, Controller, Service, Model
        - query vs sequelize
        - m:n 처리
    - FE는 page, conponent로 크게 나눔
        - page 내의 구조 계층적 vs 수평적
 
- 웹 접근성 - tab title 변경
    - document.title
    - react-helmet 활용

- 프로젝트 진행 방법
    - 26조 : core time에는 줌으로 피드백 하면서 작업, 남는 시간은 개인적으로 작업, 개별 코드 리뷰 후 모두 승인시 merge
    - 39조 : 줌, Live Share로 대부분 페어 프로그래밍, 마지막에는 개인적으로 작업, 오전 코드리뷰 후 merge
    
