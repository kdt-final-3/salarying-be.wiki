<aside>
<h1>💡 팀 컨벤션</h1>
</aside>
<br>


## Git Branch Convention
###    1. 각자 **로컬 브랜치**에서 하는 개발은 **Test Branch**에서 진행(GitFlow 전략에서의 Feature 브랜치 역할)
###    2. 개발된 기능이 정상적으로 **작동이 되는 지 확인 후 Remote의 Test 브랜치**에 Merge
###    3. 이후 하나의 **기능 단위가 마무리 될 때 Develop에 Merge**(여기서 작업 단위는 비슷한 기능의 모음을 의미)
###    4. 예를 들어 인증은 회원가입-로그인-로그아웃이 Test Branch에 전부 Merge가 되면 그 이후 Develop으로 Merge
###    5. Develop Branch에 **1차적인 개발이 완료가 되면 이후 Main Branch에 Merge**
###    6. **Refactoring** 과정에서의 변경 사항 역시 **1 ~ 3 진행하고, 완료되면 V2로 Main에 Merge**
    
<br>

## Commit Convention

```bash
{ type } : { title } - #IssueNum
```

- 가급적 제목은 영어로
- 제목과 내용 사이 빈 줄
- 현재형으로 작성
- 제목에는 type을 꼭 지정
- 내용은 문장형으로 작성
- merge, revert commit은 미리 작성된 내용을 건드리지 말 것

- {type}의 종류
    - feat: 새로운 기능 추가
    - fix: 버그 수
    - docs: 문서 수
    - conf: 패키지 매니저 등 빌드 관련 설정 수정
    - style: 코드 포맷팅, 세미콜론 추가 등 코드 변경이 없는 경우
    - refactor: 코드 리팩토링
    - test: 테스트 코드 작
    - chore: 기타 자잘한 수정 및 설정