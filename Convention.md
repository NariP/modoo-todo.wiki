# Workflow

## 1. 이슈 생성
- github repository에 개발할 단위에 해당하는 이슈를 생성한다
- 이슈 생성 컨벤션
  - 제목
    - [대분류]소분류: 작업 내용
    - e.g. `[Page]Todo: UI 추가`
  - 내용
    ```
    ### Details
    - 작업할 내용
    - 작업할 내용
    ...
    ```

## 2. 이슈에 맞는 기능 브랜치 생성
- Git-flow에 따른 브랜치 관리 참조. [우린 Git-flow를 사용하고 있어요](https://techblog.woowahan.com/2553/)
- 브랜치 생성 컨벤션
  - feature/기능이름#(이슈번호)
  - e.g. `feature/todo#3`
- 해당 브랜치에서 작업하고 PR

## 3. Pull Request
- PR 제목은 commit 컨벤션 형식과 동일
- 작업한 이슈를 closes로 닫는다.
  - closes #{이슈 번호}
- 작업 내용을 적는다.
- Labels, Assignees, Reviewers 까먹지 말고 추가한다.
- 예시 1(연결된 이슈 번호: 2) 
```
feature: 본문, 추가 내용 컴포넌트 개발

### 작업 내용
- 게시글 본문 컴포넌트 개발
- 게시글 추가 내용 컴포넌트 개발
- 게시글 레이아웃 개발

closes #2
```

# Commit Message Guideline
```
type: Subject #(이슈번호)
(공백)
body
```
- 💡 Subject, body 첫 글자는 대문자
- 💡 한글 사용 가능
- TYPE
  - feat: 새로운 기능 추가
  - fix: 버그 수정
  - design: CSS 등 사용자 UI 디자인 변경
  - style: 코드 포맷 변경 e.g. 세미 콜론 누락
  - refactor: 리팩토링
  - docs: 문서를 수정
