## Project Jobkok

기업 채용관리 서비스, JOBKOK 프로젝트에 대한 기록입니다.

## Table of Contents
1. [Technology Stack](#Technology-Stack)
2. [Goals and Objectives](#Goals-and-Objectives)
3. [GitHub Convention](#GitHub-Convention)


## Technology Stack

- 언어 : Java
- 프레임 워크 : Spring Boot
- 서버 : AWS EC2 ubuntu 20.04
- DB : MySQL, Redis
- CI / CD : github action & S3 & codedeploy
- 협업 : git, github, slack


## Goals and Objectives

- **요청기능**
  - 기업이 지원서 템플릿을 만들고 사용.
  - 지원자가 지원서를 통해 기업에 지원.
  - 지원자에게 채용 공고, 합불 알림 발송.
  - 채용 공고가 끝난 후에도 인재풀에 인재 보관 가능.

- **API 목록산출**
  - [Simple API DOCS](https://docs.google.com/spreadsheets/d/1bQmEIEEY6QkMxXKMvgl50iCiyAKU47LiidhcrUaMzME/edit#gid=1048947792)

- **API 명세서**
  - [Postman API DOCS](https://documenter.getpostman.com/view/24197090/2s93K1qzkt#d224eff4-84e7-424d-9f66-3b56547205ec)

## GitHub Convention

<details>
<summary><b>Branch Convention</b></summary>

1. 각자 로컬 브랜치에서 하는 개발은 Test Branch에서 진행(GitFlow 전략에서의 Feature 브랜치 역할)

2. 개발된 기능이 정상적으로 작동이 되는 지 확인 후 Remote의 Test 브랜치에 Merge

3. 이후 하나의 기능 단위가 마무리 될 때 Develop에 Merge(여기서 작업 단위는 비슷한 기능의 모음을 의미)

4. 예를 들어 인증은 회원가입-로그인-로그아웃이 Test Branch에 전부 Merge가 되면 그 이후 Develop으로 Merge

5. Develop Branch에 1차적인 개발이 완료가 되면 이후 Main Branch에 Merge

6. Refactoring 과정에서의 변경 사항 역시 1 ~ 3 진행하고, 완료되면 V2로 Main에 Merge

</details>

<details>
<summary><b>Commit Convention</b></summary>

```bash
type: title - #IssueNum
```

- 가급적 제목은 영어로
- 제목과 내용 사이 빈 줄
- 현재형으로 작성
- 제목에는 type을 꼭 지정
- 내용은 문장형으로 작성
- merge, revert commit은 미리 작성된 내용을 건드리지 말 것

- type 종류
    - feat: 새로운 기능 추가
    - fix: 버그 수
    - docs: 문서 수
    - conf: 패키지 매니저 등 빌드 관련 설정 수정
    - style: 코드 포맷팅, 세미콜론 추가 등 코드 변경이 없는 경우
    - refactor: 코드 리팩토링
    - test: 테스트 코드 작
    - chore: 기타 자잘한 수정 및 설정

</details>