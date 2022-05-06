## Git Rule

### 1. Issue
작업 시작 전 Issue 생성이 선행되어야 한다. Issue는 작업 단위, 기능 단위로 생성하며 생성 후 표시되는 Issue Number를 참조하여 Branch Name과 Commit Message를 작성한다.

이슈의 제목에는 기능의 대표적인 설명을 적고, 내용에는 세부적인 내용 및 작업 진행 상황을 작성한다.

이슈 생성 시 Github 오른편의 Assignee, Label, Project, Linked Pull Requests 를 적용한다. 

Assignee는 해당 이슈의 담당자, Label에는 `담당자`, `TODO`, `우선순위`등의 Label을 추가한다. 

작업 대기중인 Issue에는 `TODO`, 작업 진행 중이면 `In Progress`를, 완료된 Issue에는 `complete` Label을 추가한다.


### 1.1. Issue Naming Rule
`[<PREFIX>] <Description>` 의 양식을 준수하되, Prefix는 협업하며 맞춰가기로 한다. 또한 Prefix는 대문자를 사용한다.

</br>

---

</br>

### 2. Commit Message Convention
`[<PREFIX>] <Issue_Number> - <Description>` 의 양식을 준수한다.

- FIX : 버그, 오류 해결 `[FIX] #10 - callback error`
- ADD : Feat 이외의 부수적인 코드 추가, 라이브러리 추가, 새로운 View나 Activity 생성 `[ADD] #11 - LoginActivity` `[ADD] #12 - CircleImageView Library`
- FEAT : 새로운 기능 구현 `[FEAT] #11 - google login`
- DEL : 쓸모없는 코드 삭제 `[DEL] #12 - unnecessary import package`
- DOCS : README나 WIKI 등의 문서 개정 `[DOCS] update readme`
- REFACTOR : 내부 로직은 변경 하지 않고 기존의 코드를 개선하는 리팩토링 시 `[REFACTOR] #15 - MVP architecture to MVVM`
- CHORE : 그 이외의 잡일/ 버전 코드 수정, 패키지 구조 변경, 파일 이동, 가독성이나 변수명, reformat 등 
`[CHORE] #20 - delete unnecessary import package` `[CHORE] #21 - reformat MainActivity`
- MOD : xml 파일만 수정한 경우 `[MOD] #30 - use constraintlayout in activity_main.xml`
- TEST : 테스트 코드 추가