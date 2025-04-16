# 작업

## 할일 적기

[목록 - Vanishing Ground - Jira](https://gojh1124.atlassian.net/jira/software/projects/VG/list)

### Task 작성

![image](https://github.com/user-attachments/assets/0f3e68a0-5696-436a-8324-3f750ce45b76)

- Jira 목록 페이지에 Task를 작성해주세요.
- 필요하다면 하위 이슈(subtask)를 만들어주세요.

### 세부 사항 작성

![image 1](https://github.com/user-attachments/assets/d80a0c5c-5f9d-4887-95e7-613e776e352b)

- 레이블을 넣어주세요.
    - 원하는 레이블이 없다면 작성해서 추가해주세요.
- 담당자를 정해주세요.
- 우선 순위를 정해주세요.
- 우선 집중 기간이 필요하다면 Sprint를 만들어주세요.
- Start Date는 업무 시작 시 해당 날짜로 설정해주세요.
- 기한은 일주일이 넘지 않도록 해주세요.
    - 만일 작업량이 많아서 일주일을 초과할 경우에는 하위 이슈(subtask)로 나누어 작업해주세요.

### 상태 변경하기

![image 2](https://github.com/user-attachments/assets/3e627a8e-5a97-4c55-bfcb-c25cf788b333)

- 작업을 시작했다면 상태를 진행 중으로 변경해주세요.

## Branch 만들기

### Jira를 통해 Branch 만들기

![image 3](https://github.com/user-attachments/assets/a9d01e71-e614-4634-9f36-d0884c530d6f)

- 작업에 필요한 Branch는 Jira의 Task 목록의 세부 사항의 개발 속성에 있는 ‘브랜치 만들기’를 사용해서 만들어주세요.

### Branch 이름 정하기

![image 4](https://github.com/user-attachments/assets/151695e7-154e-44e6-9a0f-620117768c12)

- Branch 이름은 ‘type/ticket-name/branch_name’ 으로 정해주세요.
    - type의 종류는 다음과 같습니다.
        - feature: 기능 개발을 하는 branch 입니다.
        - fix: 개발 도중(develop branch 파생) 또는 테스트 도중(release branch 파생)에 나오는 issue를 해결하기 위한 branch입니다.
        - hotfix: 배포 도중(main branch 파생)에서 나오는 issue를 해결하기 위한 branch입니다.
    - ticket-name은 Jira Task에 적혀 있는 ‘키’ 속성입니다.
    - branch_name은 현재 작업할 내용에 다한 이름입니다.

![image 5](https://github.com/user-attachments/assets/f6c79f94-1d57-4296-a628-797aa7891094)

- Branch를 만들면 Jira에서 추적이 됩니다.

## Commit 하기

![image 6](https://github.com/user-attachments/assets/89422337-c253-47d2-89b5-b5f2aab13213)

- Commit 이름은 ‘[type/ticket-name] message’ 으로 작성해주세요.
    - type의 종류는 다음과 같습니다.
        - FEATURE: 새로운 기능에 대한 커밋
        - FIX: 버그 수정에 대한 커밋
        - BUILD: 빌드 관련 파일 수정에 대한 커밋
        - CHORE: 그 외 자잘한 수정에 대한 커밋
        - CI: CI 관련 설정 수정에 대한 커밋
        - DOCS: 문서 수정에 대한 커밋
        - STYLE: 코드 스타일 혹은 포맷 등에 관한 커밋
        - REFACTOR 코드 리팩토링에 대한 커밋
        - TEST 테스트 코드 수정에 대한 커밋
    - ticket-name은 jira Task에 적혀있는 ‘키’ 속성이며 Branch에 적혀있는 내용과 동일하게 작성합니다.
    - message는 현재 작업한 내용에 대한 간략한 요약입니다.

![image 7](https://github.com/user-attachments/assets/2e390c1a-6493-4a8c-8e02-1461ac40bb60)

- Commit을 하면 Jira에서 추적이 됩니다.

## Pull-Request 하기

### Pull-Request 요청

![image 8](https://github.com/user-attachments/assets/99f2690c-301b-4cc9-8986-1fb933f595ed)

- Pull-Request 제목은 ‘[type/ticket-name] title’ 으로 작성해주세요.\
    - type의 종류는 다음과 같습니다.
        - FEATURE: 새로운 기능에 대한 커밋
        - FIX: 버그 수정에 대한 커밋
        - BUILD: 빌드 관련 파일 수정에 대한 커밋
        - CHORE: 그 외 자잘한 수정에 대한 커밋
        - CI: CI 관련 설정 수정에 대한 커밋
        - DOCS: 문서 수정에 대한 커밋
        - STYLE: 코드 스타일 혹은 포맷 등에 관한 커밋
        - REFACTOR 코드 리팩토링에 대한 커밋
        - TEST 테스트 코드 수정에 대한 커밋
- Descriptoin 부분에는 이미 작성되어 있는 template이 존재하니 양식에 맞춰서 작성해주세요.
- Assignees에는 작업한 작업자들을 작성해주세요.
    - 보통은 본인 혼자 작업하긴 하지만 특수한 경우 같이 작업한 인원도 포함해주세요.
- Labels에 관련된 태그를 넣어주세요.

![image 9](https://github.com/user-attachments/assets/76867efa-85ef-4edb-b64f-e2c7cccf18f5)

- Pull-Request를 작성하면 Jira에서 추적이 가능합니다.

### Pull-Request 리뷰

![image 10](https://github.com/user-attachments/assets/3de45fdc-caa2-4545-adbe-242f31e9e3de)

- Pull-Request를 요청하면 다른 팀원 1명 이상 이를 리뷰 해야 한다.
- 코드 리뷰는 다음 위주로 확인한다.
    - 실제 브랜치 병합하는 브랜치와 Description 내에 있는 반영 브랜치의 일치 확인
    - Coding Convention 확인
    - 오탈자 확인
        - 예) cancle → cancel
    - 문법 확인
        - 예) File& GetFile() {…}
    - Assignees 와 Labels 작성 확인
    - 제목이 규칙에 맞는지 확인
- 코드 리뷰를 마치면 Finish your review에 Approve를 넣고 submit 한다.
- 리뷰 도중 문제가 있는 부분을 확인하면 Comment를 남기고 submit 한다.
    - 이때 Approve는 하지 않는다.

### Branch 삭제하기

- Pull-Request 이후에는 작업했던 Branch를 삭제하여 정리한다.

# Issue

## Issue 제안하기

![image 11](https://github.com/user-attachments/assets/2a0b23cc-c138-4cd0-a686-c45e054a0585)

- 제안 할 기능이 있거나, 버그를 발견 하면 Issue를 작성해주세요.
- Issue는 Template을 제공하고 있으니 내용에 맞게 잘 작성해주시기 바랍니다.

## Jira 작업 확인하기

![image 12](https://github.com/user-attachments/assets/6e85dbb3-d9e9-448b-9aa1-efb0f89fec85)

- Git에 Issue를 추가하면 자동으로 Jira에 작업이 등록됩니다.

## Jira 세부 사항 작성하기

![image 13](https://github.com/user-attachments/assets/baf4c3cc-186e-4d62-997b-2668c15f2a19)

- Jira에서 만들어진 작업에 세부 사항을 작성해 주세요.

## Branch 만들기

![image 3](https://github.com/user-attachments/assets/505f02ca-2bab-4493-97d5-e3bf52679ea1)

- Jira에 생성된 작업에서 Branch를 생성하고 일반적인 작업 하듯이 진행하면 됩니다.

## Issue 닫기

![image 14](https://github.com/user-attachments/assets/9f976bb8-3c63-4036-8a58-6d52bffae0ae)

- Issue를 처리하면 Git에서 Issue를 닫아주세요.

## 작업 종료

![image 15](https://github.com/user-attachments/assets/56103e2e-b17b-4176-941e-4b65bfd995a2)

- Git에서 Issue를 닫으면 자동으로 작업이 ‘완료’ 처리됩니다.