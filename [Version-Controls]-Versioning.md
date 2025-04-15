# Versioning

생성일: 2025년 4월 14일 오후 2:00
태그: Version Control
최종 편집 일시: 2025년 4월 14일 오후 8:17

# 목표

프로그램의 Version을 관리하여 배포 Build의 Version을 확인할 수 있고 배포 이후 발생한 Issue에 대하여 수정하기 용이해지며 Version이 올라감에 따라 진취감을 달성 할 수 있다.

# VCS를 통한 Version 관리 전략

## Git

### Tag

Git은 Tag라는 이름으로 Build Version을 관리하기 용이하게 Service를 제공하고 있다.

해당 Tag는 이후 GitHub의 Release를 통하여 팀 내에 배포할 수 있다.

### Branchs

- main
    - 배포가 이루어 지는 Branch
    - 이 Branch에 Pull Request 되면 기존 버전을 유지할지 Major(X.0.0) Version을 올릴지 고려한다.
- release
    - 배포 전 테스트를 진행하는 Branch
    - 이 Branch가 push 되면 Patch(0.0.X) Version을 올린다.
    - 여기서 개발된 코드가 develop Branch에 Pull Request 되면 Version을 바꾸지 않는다.
- develop
    - 개발한 feature들이 통합되는 Branch
    - 이 Branch에 Pull Request 되면 해당 Branch의 종류에 따라 Versioning을 한다.
- feature
    - 직접 코드를 작성하며 개발하는 Branch
    - 여기서 개발된 코드가 develop Branch에 Pull Request 되면 Minor(0.X.0) Version을 올린다.
- hotfix
    - 배포 Version에서 수정이 이루어지는 Branch
    - 여기서 개발된 코드가 develop Branch에 Pull Request 되면 Patch(0.0.X) Version을 올린다.

## GitHub

### Action

- GitHub의 Action을 통해 [위 조건](https://www.notion.so/Versioning-1d5934e3764180a5b1ddce88f6cf8864?pvs=21)이 발생 될 때마다 Workflow를 실행시켜 자동으로 Tag를 생성할 수 있다.
- 이때 Tag를 생성하는 Script는 Action에서 실행 할 수 있도록 Shell Script를 작성하여 GitHub에 추가하였다.

```yaml
name: Bump Version on PR to Develop

on:
  pull_request:    
    types:
      - closed
    branches:
      - develop

jobs:
  bump-version:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest

    steps:
    - name: Checkout
      uses: actions/checkout@v4
      with:
        fetch-depth: 0

    - name: Set up Git identity
      run: |
        git config user.name "github-actions"
        git config user.email "actions@github.com"
    - name: Decide version bump type
      id: bump
      run: |
        BRANCH_NAME="${{ github.event.pull_request.head.ref }}"
        echo "Source branch: $BRANCH_NAME"
        if [[ "$BRANCH_NAME" == feature/* ]]; then
          echo "version=minor" >> $GITHUB_OUTPUT
        elif [[ "$BRANCH_NAME" == fix/* || "$BRANCH_NAME" == hotfix/* ]]; then
          echo "version=patch" >> $GITHUB_OUTPUT
        else
          echo "version=none" >> $GITHUB_OUTPUT
        fi
    - name: Calculate new version
      if: steps.bump.outputs.version != 'none'
      id: version
      run: |
        chmod +x ./scripts/bump-${{ steps.bump.outputs.version }}.sh
        new_version=$(./scripts/bump-${{ steps.bump.outputs.version }}.sh)
        echo "new_version=$new_version" >> $GITHUB_OUTPUT
    - name: Tag the version
      if: steps.bump.outputs.version != 'none'
      run: |
        git tag ${{ steps.version.outputs.new_version }}
        git push origin ${{ steps.version.outputs.new_version }}
```

### Shell Script

- GitHub의 태그를 가져와서 Minor Version 또는 Patch Version을 증가시켜서 반환한다.

```bash
#!/bin/bash

# 최신 태그 가져오기
latest_tag=$(git describe --tags --abbrev=0 2>/dev/null)

if [ -z "$latest_tag" ]; then
    latest_tag="v0.0.0"
fi

# 버전 숫자 추출
version=${latest_tag#v}
IFS='.' read -r major minor patch <<< "$version"

# Minor 증가, Patch는 0으로 초기화
minor=$((minor + 1))
patch=0

new_version="v$major.$minor.$patch"
echo "$new_version"

```

```bash
#!/bin/bash

# 가장 최신 태그 가져오기
latest_tag=$(git describe --tags --abbrev=0 2>/dev/null)

if [ -z "$latest_tag" ]; then
    latest_tag="v0.0.0"
fi

# v1.2.3 → 숫자 추출
version=${latest_tag#v}
IFS='.' read -r major minor patch <<< "$version"

# Patch 증가
patch=$((patch + 1))

new_version="v$major.$minor.$patch"
echo "$new_version"

```

# Windows Version Info

*추후 작성 예정*

# 참조

## Sementic Versioning - Tom Preston-Werner

[유의적 버전 2.0.0](https://semver.org/lang/ko/)

## MSDN

[버전 정보 편집기(C++)](https://learn.microsoft.com/ko-kr/cpp/windows/version-information-editor?view=msvc-170)