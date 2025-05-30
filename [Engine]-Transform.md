# Notion Page
[Transform (Notion)](https://toothsome-diplodocus-209.notion.site/Transform-1c1ce05559d5805d953ae65a9b59c15e?source=copy_link)

# Transform

분류: GameCore  
최종 편집 일시: 2025년 5월 31일 오전 4:27

# Transform

게임 오브젝트의 계층 구조와 `Position`, `Rotation`, `Scale`을 표현하여 월드 행렬(World Matrix)을 관리하는 클래스입니다.

모든 게임 오브젝트는 반드시 `Transform`을 포함하며, 부모-자식 관계 역시 이 클래스를 통해 관리됩니다.

# public

## Position

- **타입**: `Vector3`
- **속성**: GETTER / SETTER
- **설명**: 로컬 좌표계 기준 위치를 나타냅니다. 위치를 변경하면 `_hasChanged`가 true로 설정됩니다.

---

## Rotation

- **타입**: `Quaternion`
- **속성**: GETTER / SETTER
- **설명**: 로컬 좌표계 기준 회전을 나타냅니다. 변경 시 `_eulerAngle`도 함께 업데이트됩니다.

---

## EulerAngle

- **타입**: `Vector3`
- **속성**: GETTER / SETTER
- **설명**: 회전을 오일러 각(디그리)로 표현한 값입니다. 변경 시 `Rotation`도 함께 변경됩니다.

---

## Scale

- **타입**: `Vector3`
- **속성**: GETTER / SETTER
- **설명**: 로컬 좌표계 기준 크기입니다.

---

## GameObject& GetGameObject()

- **리턴 타입**: `GameObject&`
- **설명**: 해당 Transform이 소속된 GameObject 참조를 반환합니다.

---

## int GetChildCount()

- **리턴 타입**: `int`
- **설명**: 자식 Transform의 수를 반환합니다.

---

## Transform* GetRoot()

- **리턴 타입**: `Transform*`
- **설명**: 계층 구조의 최상위 부모 Transform을 반환합니다.

---

## Transform* GetParent()

- **리턴 타입**: `Transform*`
- **설명**: 현재 Transform의 부모 Transform을 반환합니다.

---

## bool GetHasChanged()

- **리턴 타입**: `bool`
- **설명**: 현재 프레임에서 Transform 속성(Position, Rotation 등)이 변경되었는지 여부를 반환합니다.

---

## const Matrix& LocalToWorldMatrix

- **리턴 타입**: `const Matrix&`
- **설명**: 로컬 좌표계를 월드 좌표계로 변환하는 행렬입니다. 내부적으로 `GetWorldMatrix()` 호출.

---

## const Matrix& WorldToLocalMatrix

- **리턴 타입**: `const Matrix&`
- **설명**: 월드 좌표계를 로컬 좌표계로 변환하는 역행렬입니다. 내부적으로 `GetInversWorldMatrix()` 호출.

---

## const Matrix& LocalToLocalMatrix

- **리턴 타입**: `const Matrix&`
- **설명**: 로컬 좌표계에서의 변환 행렬입니다. 내부적으로 `GetLocalMatrix()` 호출.

---

## std::weak_ptr<GameObject> GetWeakPtr()

- **리턴 타입**: `std::weak_ptr<GameObject>`
- **설명**: GameObject의 WeakPtr을 반환합니다.

---

## void DetachChildren()

- **설명**: 모든 자식 Transform을 분리시켜 독립적인 루트 Transform으로 만듭니다.

---

## void SetParent(Transform* p)`/`void SetParent(Transform& p)

- **설명**: 부모 Transform을 설정합니다. `nullptr`을 넘기면 루트가 됩니다.

---

## Transform* GetChild(int index)

- **리턴 타입**: `Transform*`
- **설명**: 인덱스를 통해 자식 Transform을 반환합니다. 범위를 벗어나면 `nullptr` 반환.

---

## Transform* Find(std::string_view name)

- **리턴 타입**: `Transform*`
- **설명**: 자식 중 이름이 일치하는 Transform을 반환합니다.
    
    `'/'` 포함 시 계층적 탐색이 가능합니다.
    
    주의: `/`가 이름에 포함된 GameObject는 검색되지 않음.
    

---

## void Rotate(const Vector3& axis, float angle, Space relativeTo = Space::LOCAL)

- **설명**: 지정한 축을 기준으로 Transform을 회전시킵니다.
    
    `Space::LOCAL`이면 로컬 축 기준, `Space::WORLD`이면 월드 축 기준으로 회전합니다.
    
    내부적으로 회전 후 정규화 처리도 수행합니다.
    

---

## const Matrix& GetWorldMatrix()

- **리턴 타입**: `const Matrix&`
- **설명**: Transform의 월드 행렬을 반환합니다.

---

## const Matrix& GetLocalMatrix()

- **리턴 타입**: `const Matrix&`
- **설명**: Transform의 로컬 행렬을 반환합니다. 부모가 없으면 월드 행렬과 동일합니다.

---

## const Matrix& GetInversWorldMatrix()

- **리턴 타입**: `const Matrix&`
- **설명**: 월드 행렬의 역행렬을 반환합니다. 로컬로의 변환에 사용됩니다.

---

## static Quaternion EulerToQuaternion(const Vector3& degAngle)

- **리턴 타입**: `Quaternion`
- **설명**: 오일러 각(디그리 단위)을 쿼터니언으로 변환합니다.

---

## static void ForeachDFS(Transform& root, Func func)

- **설명**: DFS(깊이 우선 탐색) 방식으로 루트부터 모든 자식 Transform에 대해 함수를 실행합니다.

---

## static void ForeachBFS(Transform& root, Func func)

- **설명**: BFS(너비 우선 탐색) 방식으로 루트부터 모든 자식 Transform에 대해 함수를 실행합니다.