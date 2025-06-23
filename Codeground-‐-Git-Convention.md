# Codeground – Git Convention

## 1. 커밋 메시지 작성 규칙

- **커밋 헤더**
<br>:gitmoji: [TYPE] 요약

- 예시: `:sparkles: [FEAT] 로그인 페이지 구현`

- **커밋 설명(Description)**
- "어떤 파일의 어느 부분을 어떻게 추가/수정/삭제했는지"를 명확하게 작성

**예시**
* src/pages/LoginPage.jsx에 로그인 폼 컴포넌트 및 입력 validation 추가
* src/api/user.js에 로그인 API 함수 구현


---

## 2. 주요 gitmoji와 Prefix 종류

| gitmoji                       | Prefix     | 의미                | 예시                                          |
|-------------------------------|------------|---------------------|-----------------------------------------------|
| :sparkles:                    | [FEAT]     | 기능 추가           | :sparkles: [FEAT] 회원가입 API 구현           |
| :bug:                         | [FIX]      | 버그 수정           | :bug: [FIX] 로그인 오류 해결                  |
| :recycle:                     | [REFACTOR] | 코드 리팩토링       | :recycle: [REFACTOR] 코드 구조 개선           |
| :memo:                        | [DOCS]     | 문서/주석 추가/수정 | :memo: [DOCS] README 사용법 추가              |
| :lipstick:                    | [STYLE]    | UI/스타일 관련      | :lipstick: [STYLE] 버튼 디자인 변경           |
| :art:                         | [STYLE]    | 코드 포맷/스타일    | :art: [STYLE] prettier 적용                   |
| :white_check_mark:            | [TEST]     | 테스트 코드         | :white_check_mark: [TEST] 회원가입 테스트 추가|
| :construction_worker:         | [CI]       | CI/CD 설정          | :construction_worker: [CI] GitHub Actions 추가|
| :package:                     | [CHORE]    | 패키지/환경설정 등  | :package: [CHORE] dependencies 업데이트       |
| :truck:                       | [RENAME]   | 파일/이름 변경      | :truck: [RENAME] LoginPage.jsx → SignIn.jsx   |
| :fire:                        | [REMOVE]   | 코드/파일 삭제      | :fire: [REMOVE] 불필요한 코드 제거            |

> 전체 gitmoji는 [gitmoji.dev](https://gitmoji.dev/)에서 참고

---

## 3. 커밋 메시지 예시

**헤더:**  
`:sparkles: [FEAT] 회원가입 기능 구현`

**Description:**
* src/pages/SignUpPage.jsx 신규 작성, 회원가입 폼 및 유효성 검사 추가
* src/api/user.js에 registerUser API 함수 추가
* styles/SignUpForm.module.css 스타일 추가

## 4. Description(본문) 작성 가이드

- **무엇을(What):** 어떤 파일, 함수, 컴포넌트에서
- **어떻게(How):** 어떤 방식/로직/수정으로
- **왜(Why, optional):** 필요하다면 목적도 추가

**예시**
- src/components/NavBar.jsx에서 프로필 메뉴 토글 기능 추가 (상단바 UX 개선)
- src/utils/validator.js의 validateEmail 함수 정규식 수정 (특수문자 처리)

---

> 팀원 모두가 이 규칙을 준수하며, 필요시 프로젝트 상황에 따라 추가/수정합니다.