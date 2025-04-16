# Git Branch 전략

## 전략 비교

| 전략 이름 | 브랜치 구성 | 장점 | 단점 | 추천 상황 |
| --- | --- | --- | --- | --- |
| **Git Flow** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | 릴리즈 관리에 강함<br>구조가 명확함<br>대규모 협업에 적합 | 구조가 복잡<br>빠른 배포 어려움<br>브랜치 많아짐 | 장기 프로젝트<br>대규모 팀<br>릴리즈 중심 개발 |
| **GitHub Flow** | `main`, `feature/*` | 단순하고 빠름<br>CI/CD에 적합<br>애자일 개발에 유리 | 릴리즈 계획이 불분명할 수 있음<br>긴급 수정 시 혼란 가능 | 스타트업<br>소규모 팀<br>빠른 배포가 중요한 경우 |
| **GitLab Flow** | `main`, `feature/*`, `staging`, `production`, 이슈 기반 브랜치 | 환경 기반 배포와 잘 맞음<br>유연한 구조<br>이슈 추적과 연계 용이 | 도입 설계 필요<br>팀 규칙이 중요 | 다양한 배포 환경<br>이슈 중심 개발<br>중규모 이상 팀 |
| **Trunk-Based Dev** | `main` 또는 `trunk`만 사용 | 브랜치 충돌 최소화<br>빠른 개발 사이클<br>CI/CD 최적화 | 높은 테스트 자동화 필요<br>숙련도 요구<br>Feature Toggle 필요 | 매우 빠른 개발 주기<br>테스트 자동화 완료된 팀 |
| **One-Flow** | `main`, `feature/*` | Git Flow보다 단순<br>핫픽스/릴리즈 관리 간결<br>구조는 유지됨 | 릴리즈 자동화 없으면 불편<br>Git Flow 사용자에겐 낯설 수 있음 | Git Flow는 부담되지만 구조는 필요할 때 |

## Git Flow
📢 Vincent Driessen이 개발한 Git 사용 전략 방법론이다.
![Untitled](https://github.com/user-attachments/assets/b798aa30-6f4a-4e1e-88b1-1d31eb7d151b)
- **master** : 기준이 되는 Branch로 제품을 배포하는 Branch입니다.
- **develop** : 개발 Branch로 개발자들이 이 Branch를 기준으로 각자 작업한 기능들을 합칩니다.
- **feature** : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치에 합칩니다.
- **release** : 배포를 위해 master Branch로 보내기 전에 먼저 QA를 하기 위한 Branch 입니다.
- **hotfix** : master Branch로 배포를 했는데 버그가 생겼을 때 긴급 수정하는 Branch 입니다.

## 우리의 Git 전략

### Rule

- **작업하기 전 먼저 Fetch 및 Pull을 진행**한다.
- 항상 작업이 완료되고 **Build가 정상적으로 되는 것만 Commit**한다.
- **병합 하기 전 먼저 병합 대상 Branch에서 작업 중인 Branch로 병합**한다.
- 병합 할 때는 Build가 가능하고 Runtime Error가 발생하지 않도록 먼저 확인하고 병합한다.
- 병합 하기 전 TODO 주석과 Debug code를 모두 제거하고 병합한다.

### Branch

- 개발 초기를 제외하고 자신이 개발할 feature Branch만 생성 할 수 있다.
    - 규칙은feature/ticket-name/[feature_name]이다.
    
    | 접두사 | feature/ticket-name/ |
    | --- | --- |
    | 표기법 | lower_snake_case |
    | 예시 | feature/VG-12/level_design, feature/VG-18/fade |
- 자신이 작업 중인 feature Branch에서만 작업 할 수 있다.
- feature가 작업이 완료되면 develop Branch로 병합한다.
- develop 또는 release에서 발견 된 이슈는 fix Branch를 생성하여 수정한다.
    - 규칙은fix/ticket-name/[issue_name]이다.
    
    | 접두사 | fix/ticket-name/ |
    | --- | --- |
    | 표기법 | lower_snake_case |
    | 예시 | fix/VG-12/level_design, fix/VG-18/fade |
- main에서 발견 된 이슈는 hotfix Branch를 생성하여 수정한다.
    - 규칙은hotfix/ticket-name/[issue_name]이다.
    
    | 접두사 | hotfix/ticket-name/ |
    | --- | --- |
    | 표기법 | lower_snake_case |
    | 예시 | hotfix/VG-12/level_design, fix/VG-18/fade |

---

- **main** : 배포를 위한 Branch로서 프로젝트 마감 직전에 사용할 Branch이다.
- **hotfix** : 배포 이후 긴급 수정을 위한 Branch로서 프로젝트 마감 이후 발표 이전에 사용할 Branch이다.
- **release** : 배포 전 QA를 진행하기 위한 Branch로서 개발 이후 프로젝트 마감 전에 사용할 Branch이다.
- **develop** : 작업한 모듈들을 병합하는 Branch로서 직접적으로 develop Branch에서 작업하지는 않는다.
- **feature** : 개발자들이 직접 작업하는 Branch이며 작업한 내용은 develop Branch로 병합이 이루어 지고 개발이 완료된 feature Branch는 삭제된다.

### Flow

1. main Branch에 Initialize Commit을 Push한다.
2. main Branch에서 develop Branch로 분기한다.
3. **develop Branch에서 feature Branch로 분기한다.**
4. **feature Branch에서 개발이 완료되면 develop Branch로 병합한다.**
5. **feature Branch는 삭제한다.**
6. **새로운 기능을 개발 할 때는 4번부터 반복한다.**
7. 배포 버전 개발이 끝나면 develop Branch에서 release Branch로 분기한다.
8. release Branch에서 검수 작업을 진행한다.
9. 검수 작업이 완료되면 release Branch에서 develop Branch로 병합한다.
10. realease Branch에서 main Branch로 병합한다.
11. main Branch를 배포한다.
12. main Branch에서 문제가 발생할 시 hotfix Branch로 분기한다.
13. hotfix Branch에서 작업하고 이후 main Branch와 develop Branch로 병합한다.

# Template

## Commit

```markdown
[FEATURE] 새로운 기능에 대한 커밋
[FIX] 버그 수정에 대한 커밋
[BUILD] 빌드 관련 파일 수정에 대한 커밋
[CHORE] 그 외 자잘한 수정에 대한 커밋
[CI] CI 관련 설정 수정에 대한 커밋
[DOCUMENT] 문서 수정에 대한 커밋
[STYLE] 코드 스타일 혹은 포맷 등에 관한 커밋 
[REFACTOR] 코드 리팩토링에 대한 커밋
[TEST] 테스트 코드 수정에 대한 커밋
```

## Pull Request

```markdown
**Pull Request 제목은 위에 커밋 메시지와 동일하게 작성해주세요.(아래 예시 처럼)**

[FEATURE] 새로운 기능에 대한 풀 리퀘스트
[FIX] 버그 수정에 대한 풀 리퀘스트
[BUILD] 빌드 관련 파일 수정에 대한 풀 리퀘스트
[CHORE] 그 외 자잘한 수정에 대한 풀 리퀘스트
[CI] CI 관련 설정 수정에 대한 풀 리퀘스트
[DOCUMENT] 문서 수정에 대한 풀 리퀘스트
[STYLE] 코드 스타일 혹은 포맷 등에 관한 풀 리퀘스트 
[REFACTOR] 코드 리팩토링에 대한 풀 리퀘스트
[TEST] 테스트 코드 수정에 대한 풀 리퀘스트
```

```markdown## 
🎯 반영 브랜치
develop <- feature/VG-/feature_name

---

## 🛠️ 변경 사항
- 어떤 작업을 했는지 요약
- 주요 변경 사항 bullet point로 작성

---

## ✅ 체크리스트
- [ ] 코드에 불필요한 로그는 제거했나요?
- [ ] 코드에 불필요한 주석은 제거했나요?
- [ ] 새로운 컴포넌트/함수에 대해 테스트 코드를 작성했나요?
- [ ] 코드 스타일 가이드를 따랐나요?

---

## 📎 참고 이슈
관련된 Git Issue 번호와 Jira Ticket Number 링크  
- Git Issue: #
- Jira Ticket Number: VG-
```

## Issue
### 버그 제보
버그 제보 Template으로 작성
```YAML
name: 버그 제보
description: 발생한 버그를 제보합니다. 생성된 이슈는 Jira와 연동되며, branch가 자동으로 생성됩니다.
title: "[BUG] 이슈 이름을 작성해주세요."
labels: ["bug"]
assignees:
  - Scarecrow37
body:
  - type: input
    id: parentKey
    attributes:
      label: 🎟️ 상위 에픽 (Ticket Number)
      description: 상위 에픽의 Ticket Number를 기입해주세요
      placeholder: VG-00
    validations:
      required: true

  - type: input
    id: branch
    attributes:
      label: 🌳 브랜치명 (Branch)
      description: 영어로 브랜치명을 작성해주세요
      placeholder: feature_
    validations:
      required: true
      
  - type: input
    id: description
    attributes:
      label: 🐛 버그 설명 (Description)
      description: 발생한 버그에 대한 명확하고 간결한 설명을 작성해주세요.
    validations:
      required: true
      
  - type: textarea
    id: reappearance
    attributes:
      label: 🪜 재현 방법 (Reappearance)
      description: 발생한 상황의 단계를 구체적으로 설명해 주세요.
      value: |
        1. Situation1
        2. Situation2
    validations:
      required: true
      
  - type: input
    id: expectancy
    attributes:
      label: 🪄 예상한 동작 (Expectancy)
      description: 정상적으로 기대한 동작에 대한 명확하고 간결한 설명을 작성해주세요.
    validations:
      required: true
      
  - type: textarea
    id: screenshot
    attributes:
      label: 📷 스크린샷 첨부 (screenshot)
      description: 문제의 설명에 도움이 될 스크린샷이 있다면 첨부해 주세요.
    validations:
      required: false
      
  - type: textarea
    id: hardware
    attributes:
      label: 🖥️ 하드웨어 정보 (Hardware)
      description: 다음 정보를 작성해주세요.
      value: |
        - OS: [예: Windows 11 24H2]
        - CPU: [예: Intel(R) Core(TM) i9-14900KF]
        - GPU: [예: NVIDIA GeForce RTX 4080 SUPER]
        - Memory: [예: 128GB]
        - Project Version [예: Version 0.1.1]
    validations:
      required: false
      
  - type: input
    id: additional
    attributes:
      label: 📝 추가 사항 (Additional)
      description: 문제와 관련된 기타 정보를 추가해주세요.
    validations:
      required: false
      
  - type: textarea
    id: subtasks
    attributes:
      label: ✅ 체크리스트(Subtasks)
      description: 해당 기능에 대해 필요한 작업목록을 작성해주세요.
      value: |
        - [ ] Task1
        - [ ] Task2
    validations:
      required: true
```

### 기능 요청
기능 요청 Template으로 작성
```YAML
name: 기능 요청
description: 필요한 기능을 요청합니다. 생성된 이슈는 Jira와 연동되며, branch가 자동으로 생성됩니다.
title: "[FEATURE] 이슈 이름을 작성해주세요."
labels: ["enhancement"]
body:
  - type: input
    id: parentKey
    attributes:
      label: 🎟️ 상위 에픽 (Ticket Number)
      description: 상위 에픽의 Ticket Number를 기입해주세요
      placeholder: VG-00
    validations:
      required: true

  - type: input
    id: branch
    attributes:
      label: 🌳 브랜치명 (Branch)
      description: 영어로 브랜치명을 작성해주세요
      placeholder: feature_
    validations:
      required: true
      
  - type: input
    id: purpose
    attributes:
      label: 📢 이유 (Purpose)
      description: 이 기능이 필요한 이유를 작성해주세요.
    validations:
      required: true
      
  - type: input
    id: goal
    attributes:
      label: 🎯 목표 (Goal)
      description: 이 기능이 어떠한 동작을 하면 좋을지 작성해주세요.
    validations:
      required: true
      
  - type: input
    id: idea
    attributes:
      label: 💡 방법 (Idea)
      description: 이 기능을 만들기 위한 방법을 고려해본 적 있다면 작성해주세요.
    validations:
      required: false
      
  - type: input
    id: additional
    attributes:
      label: 📝 추가 사항 (Additional)
      description: 기능 요청에 대한 추가 사항이 존재하면 작성해주세요.
    validations:
      required: false

  - type: textarea
    id: subtasks
    attributes:
      label: ✅ 체크리스트(Subtasks)
      description: 해당 기능에 대해 필요한 작업목록을 작성해주세요.
      value: |
        - [ ] Task1
        - [ ] Task2
    validations:
      required: true
```

### 그 외
Blank 템플릿으로 작성

# 방법
## Issue
### Issue 등록
![image](https://github.com/user-attachments/assets/d9c7ae44-5457-43ab-a044-df9d3f65d477)


## Pull Request

### Pull Request 확인
![A](https://github.com/user-attachments/assets/88017785-c448-40c3-bc68-87f6e4406404)

📢 Repository에 등록된 Pull Request를 모두 확인할 수 있습니다.


### Pull Request 등록

![B](https://github.com/user-attachments/assets/335bb980-96d9-4d98-9def-5433a18c882c)

1. Pull Request 내용을 한번에 설명해줄 제목과 상세 내용을 등록하고 우측 표시에 있는 리뷰어 기능을 통해 리뷰를 달아줄 사람을 지정해준다.

![C](https://github.com/user-attachments/assets/8de8b5ec-8233-4a58-bc14-3d479337ce0c)

![D](https://github.com/user-attachments/assets/b9bcaf93-6ceb-4d85-a19b-dd357d430198)

1. 리뷰어로 지정이된 사람은 이렇게 해당 리퀘스트에 들어왔을 때 상단에 리뷰버튼이 표시된다.

![E](https://github.com/user-attachments/assets/709579d5-431d-4315-8d4b-0a096b60fca8)

![F](https://github.com/user-attachments/assets/ba9fd9e3-de3b-4dcc-b74f-8d6023fd48cb)

1. 설정된 리뷰어의 허락이 완료되면 설정된 main branch로 머지가 가능하다.

### Pull Request Merge

![G](https://github.com/user-attachments/assets/915084b6-b896-43aa-ac8e-517623d585b9)

![H](https://github.com/user-attachments/assets/96a5fa73-b718-43fd-9b66-411c7c7ef225)

- **Create a merge commit** : 모든 해당하는 push의 모든 commit이 함께 등록된다.
- Squash and merge : 모든 commit을 하나의 commit으로 만들어 등록한다.
- Rebase and merge : Rebase를 이용해서 commit을 라인을 한줄로 만들어서 관리한다.

![I](https://github.com/user-attachments/assets/9d46232d-f285-444d-aefb-d55905a0d34e)

- Merge 작업 후 feature branch는 삭제한다.

### Pull Request Conflict

![J](https://github.com/user-attachments/assets/d7e02ee5-e9a2-455b-9aa3-ce1fe85b5012)

1. 충돌이 발생했을 때 위 처럼 표시된다. 표시에 있는 버튼을 클릭하면 충돌을 해결하는 페이지로 이동된다.

![K](https://github.com/user-attachments/assets/bf028979-f796-43e5-9c84-1acc6e33e066)

1. 충돌을 해결하고 해당표시를 클릭한다.

![L](https://github.com/user-attachments/assets/4d0843ca-cb4f-4758-a880-46fa769b5b58)

1. 해당표시처럼 초록색으로 되면 충돌이 해결된 것이고 버튼을 누르면 충돌해결이 완료된다.

![M](https://github.com/user-attachments/assets/eaf7cad5-582d-465b-a563-e745ad05a4ca)

1. 충돌이 모두 해결되었다면 merge를 진행하면 된다.

# 참조

## Git

[Git](https://git-scm.com/)

## Git Hub

[GitHub · Build and ship software on a single, collaborative platform](https://github.com/)

[GitHub 흐름 - GitHub Docs](https://docs.github.com/ko/get-started/quickstart/github-flow)

## Git Flow Cheatsheet

[git-flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/index.ko_KR.html)

## GitHub Gist [ihoneymon]

[git 을 기반으로 git-flow를 사용하여 애플리케이션 배포버전을 관리하자.](https://gist.github.com/ihoneymon/a28138ee5309c73e94f9)