# Notion Page
[Transform (Notion)](https://toothsome-diplodocus-209.notion.site/Transform-1c1ce05559d5805d953ae65a9b59c15e?source=copy_link)

# Transform

분류: GameCore  
최종 편집 일시: 2025년 8월 13일 오후 3:44

# 1. 개요

`Transform` 클래스는 모든 `GameObject`가 반드시 하나씩 가지는 핵심 요소로, 씬(Scene) 내에서 해당 `GameObject`의 **위치(Position), 회전(Rotation), 크기(Scale)**를 정의합니다.

또한, `Transform`은 부모-자식 관계를 통해 `GameObject` 간의 계층 구조(Hierarchy)를 형성하는 역할을 합니다. 이 계층 구조를 통해 하나의 `GameObject`를 움직이면 그 자식들이 모두 함께 따라 움직이는 등, 복잡한 씬을 효율적으로 구성하고 관리할 수 있습니다.

# 2. 주요 개념

## 로컬(Local) vs 월드(World) 공간

`Transform`은 두 가지 좌표 공간의 개념을 사용합니다.

- **로컬 공간 (Local Space)**: 부모 `Transform`을 기준으로 한 상대적인 위치, 회전, 크기입니다. `Position`, `Rotation`, `Scale` 프로퍼티로 직접 제어하는 값들이 바로 로컬 값입니다.
- **월드 공간 (World Space)**: 씬의 절대적인 원점을 기준으로 한 위치, 회전, 크기입니다. `GetWorldMatrix()`를 통해 얻는 월드 행렬이 이에 해당하며, 이 행렬은 부모로부터 최상위 루트까지의 모든 `Transform` 정보를 곱하여 계산됩니다.

## Dirty Flag 최적화

`Transform`의 값이 변경될 때마다 월드 행렬을 계산하는 것은 비효율적입니다. 이 클래스는 `_hasChanged`라는 'Dirty Flag'를 사용하여 이 문제를 최적화합니다.

1. `Position`, `Rotation`, `Scale` 등 로컬 값이 변경되면 `_hasChanged` 플래그가 `true`로 설정됩니다.
2. 실제로 월드 행렬이 필요한 시점(주로 렌더링 파이프라인)에 이 플래그를 확인합니다.
3. `_hasChanged`가 `true`일 경우에만 `UpdateMatrix()`를 호출하여 월드 행렬을 다시 계산하고, 플래그를 `false`로 되돌립니다.
4. 값이 변경되지 않은 프레임에서는 행렬 계산을 건너뛰어 불필요한 연산을 줄입니다.

## 계층 구조 순회 (Hierarchy Traversal)

`Transform`은 자식 노드들을 순회하기 위한 다양한 정적(static) 헬퍼 함수를 제공합니다.

- **`ForeachDFS(Transform& root, ...)`**: 깊이 우선 탐색(Depth-First Search) 방식으로 `root`부터 모든 자식을 순회합니다.
- **`ForeachBFS(Transform& root, ...)`**: 너비 우선 탐색(Breadth-First Search) 방식으로 `root`부터 모든 자식을 순회합니다.
- **`ForeachPostOrder(Transform& root, ...)`**: 후위 순회 방식으로 자식 노드를 먼저 방문한 후 부모 노드를 방문합니다.

# 3. 주요 API 및 사용법

## 프로퍼티

- **`Position`** (`Vector3`): 부모에 대한 상대적인 위치입니다.
- **`Rotation`** (`Quaternion`): 부모에 대한 상대적인 회전입니다.
- **`EulerAngle`** (`Vector3`): 부모에 대한 상대적인 회전 값을 오일러 각(Degree)으로 나타낸 것입니다. `Rotation` 쿼터니언과 자동으로 동기화됩니다.
- **`Scale`** (`Vector3`): 부모에 대한 상대적인 크기입니다.
- **`Parent`** (`Transform*`, 읽기 전용): 부모 `Transform`의 포인터입니다. 부모가 없으면 `nullptr`입니다.
- **`Root`** (`Transform*`, 읽기 전용): 계층 구조의 최상위 `Transform`입니다. 부모가 없으면 자기 자신입니다.
- **`ChildCount`** (`int`, 읽기 전용): 직속 자식의 개수입니다.
- **`Forward` / `Up` / `Right`** (`Vector3`, 읽기 전용): `Transform`의 월드 공간 기준 앞/위/오른쪽 방향 벡터입니다.

## 멤버 함수

### 계층 관리

- **`SetParent(Transform* p, bool worldPositionStays = true)`**: 이 `Transform`의 부모를 `p`로 설정합니다. `worldPositionStays`가 `true`이면, 부모가 바뀌더라도 월드 공간에서의 위치, 회전, 크기는 그대로 유지됩니다.
- **`GetChild(int index) const`**: `index`에 해당하는 직속 자식 `Transform`을 반환합니다.
- **`DetachChildren()`**: 모든 직속 자식과의 부모-자식 관계를 끊습니다.
- **`Find(std::string_view name) const`**: 직속 자식 중에서 `name`을 가진 `Transform`을 찾아 반환합니다.

### 행렬 및 좌표 변환

- **`GetWorldMatrix()`**: 로컬 공간에서 월드 공간으로 변환하는 행렬을 반환합니다.
- **`GetLocalMatrix()`**: 부모 공간에서 로컬 공간으로 변환하는 행렬을 반환합니다.
- **`GetInversWorldMatrix()`**: 월드 공간에서 로컬 공간으로 변환하는 행렬을 반환합니다.
- **`Rotate(const Vector3& axis, float angle, Space relativeTo = Space::LOCAL)`**: `axis`를 축으로 `angle`만큼(degree) `Transform`을 회전시킵니다.

## 사용 예시

```cpp
// player와 gun 오브젝트가 있다고 가정
Transform& playerTr = playerObject->transform;
Transform& gunTr = gunObject->transform;

// 1. 총을 플레이어의 자식으로 만들기
// (월드 좌표는 유지하면서 부모-자식 관계만 설정)
gunTr.SetParent(playerTr, true);

// 2. 로컬 위치와 회전 설정 (플레이어 기준)
gunTr.Position = Vector3(0.5f, 0, 0.2f); // 플레이어의 오른쪽 앞
gunTr.EulerAngle = Vector3(0, -90, 0);

// 3. 플레이어를 월드 기준으로 이동
Vector3 currentPos = playerTr.Position;
currentPos.x += 5.0f * UmTime.DeltaTime();
playerTr.Position = currentPos; // 플레이어가 움직이면 자식인 총도 함께 따라감

// 4. 총이 앞을 보도록 방향 벡터 사용
Vector3 bulletStartPos = gunTr.GetWorldMatrix().Translation();
Vector3 bulletDirection = gunTr.Forward;
FireBullet(bulletStartPos, bulletDirection);

```

# 4. 내부 구현 상세

## 월드 행렬 계산 (`UpdateMatrix`)

`_hasChanged` 플래그가 `true`일 때 호출되어, 자신과 모든 자식의 월드 행렬을 재귀적으로 갱신합니다.

```cpp
void Transform::UpdateMatrix()
{
    // 1. 자신의 루트부터 모든 자식을 순회 (DFS)
    Transform* root = _root ? _root : this;
    ForeachDFS(*root, [](Transform* curr)
    {
        // 2. 자신의 로컬 행렬 계산 (Scale * Rotation * Translation)
        curr->_localMatrix = Matrix::CreateScale(curr->_scale) *
                             Matrix::CreateFromQuaternion(curr->_rotation) *
                             Matrix::CreateTranslation(curr->_position);

        // 3. 부모가 있으면 부모의 월드 행렬을 곱해주고, 없으면 로컬 행렬이 곧 월드 행렬
        if (curr->_parent == nullptr)
        {
            curr->_worldMatrix = curr->_localMatrix;
        }
        else
        {
            curr->_worldMatrix = curr->_localMatrix * curr->_parent->_worldMatrix;
        }

        // 4. 월드 역행렬과 방향 벡터들도 함께 갱신
        curr->_inversWorldMatrix = curr->_worldMatrix.Invert();
        curr->_forward = Vector3(curr->_worldMatrix._31, curr->_worldMatrix._32, curr->_worldMatrix._33);
        curr->_forward.Normalize();
        // ... (Up, Right 벡터도 동일하게 계산) ...
    });
}

```

## 부모 설정 (`SetParentEx`)

부모를 설정할 때 `worldPositionStays` 옵션을 처리하는 로직이 포함됩니다.

```cpp
void Transform::SetParentEx(Transform* p, bool worldPositionStays, bool callEvent)
{
    auto ComputeLocalTransform = [this, p, worldPositionStays]() {
        // worldPositionStays가 true일 경우
        if (worldPositionStays)
        {
            // 1. 나의 현재 월드 행렬을 가져온다.
            const Matrix& myWorldMatrix = this->GetWorldMatrix();
            Matrix myLocalMatrix;

            if (p) // 2. 새로운 부모가 있다면,
            {
                //    부모의 월드 역행렬을 나의 월드 행렬에 곱하여
                //    새로운 부모 기준의 로컬 행렬을 계산한다.
                const Matrix& parentWorldMatrix = p->GetWorldMatrix();
                Matrix parentInverseMatrix = parentWorldMatrix.Invert();
                myLocalMatrix = myWorldMatrix * parentInverseMatrix;
            }
            else // 3. 부모가 없다면(루트가 됨), 나의 월드 행렬이 곧 로컬 행렬이 된다.
            {
                myLocalMatrix = myWorldMatrix;
            }
            // 4. 계산된 새 로컬 행렬로부터 position, rotation, scale 값을 역산하여 멤버에 저장한다.
            myLocalMatrix.Decompose(_scale, _rotation, _position);
        }
    };

    // ...
    ComputeLocalTransform(); // 로컬 값 재계산
    EraseParent(callEvent);  // 이전 부모와의 관계 해제
    // ... 새로운 부모-자식 관계 설정 ...
}

```

# 편집 기록

## 25-08-13

- 문서의 가독성 개선
- 편집 기록 추가