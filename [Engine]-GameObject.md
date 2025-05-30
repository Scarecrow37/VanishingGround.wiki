# Notion Page
[GameObject (Notion)](https://toothsome-diplodocus-209.notion.site/GameObject-1c1ce05559d58041b865d2d09d10bc8b?pvs=4)

# GameObject

분류: GameCore  
최종 편집 일시: 2025년 5월 31일 오전 4:08

# 게임 오브젝트

게임 Scene의 기반이 되는 컨테이너입니다.

유니티 엔진의 게임오브젝트를 참고해 설계했습니다.

유니티 방식의 오브젝트와 컴포넌트를 선택한 이유는 다음과 같습니다.

1. 오브젝트와 컴포넌트의 명확한 기능 분리
2. 유니티 엔진을 참고해 엔진 용어에 대한 통일을 통해 타 파트와 소통 강화

오브젝트는 각 오브젝트의 씬 그래프(Scene Graph)를 표현할 수 있는 `Transform` 클래스를 멤버 변수로 반드시 포함하며, `std::vector`를 통해 컴포넌트들을 관리합니다. 이를 통해 다양한 기능을 수행하는 컨테이너 역할을 합니다.
게임 오브젝트의 생성은 `GameObjectFactory` 클래스에서 관리하며, 생성된 오브젝트는 `SceneManager`가 관리하여 실질적인 게임 루프가 실행되도록 합니다.

## 언리얼 VS 유니티

| 항목 | Unity - GameObject | Unreal Engine - Actor |
| --- | --- | --- |
| **기본 클래스** | `GameObject` | `AActor` |
| **컴포넌트 시스템** | 컴포넌트 기반 구조 (모든 기능은 컴포넌트로 확장) | 컴포넌트 기반 구조지만 기본 Actor에도 여러 기능 포함 |
| **Transform** | GameObject당 하나의 `Transform` 이 위치/회전/스케일 담당 | `RootComponent`가 위치/회전/스케일 담당 |

유니티는 오브젝트와 컴포넌트의 기능이 명확합니다. 게임오브젝트는 오로지 컴포넌트를 담는 컨테이너이며, Transform을 반드시 포함합니다. Transform을 통해 각 오브젝트간 계층구조 및 Transform Matrix을 표현하며, 실질적인 Life cycle과 기능들은 Component가 담당하며 재사용을 유도합니다.

언리얼은 AActor는 컴포넌트를 담는 컨테이너와 동시에 레벨에 배치 가능한 오브젝트를 뜻합니다.

AActor를 상속받는 다양한 기본 기능을 포함하는 Actor 파생 클래스들이 다양하게 존재하며 기능을 위한 Life Cycle 함수들도 존재합니다. Transform은 기본적으로 RootComponent를 통해 표현하며 계층구조를 Component끼리 표현하면서 동시에 각 기능을 구현한 Component도 가질 수 있습니다.

# public

## GenerateUniqueName

`static std::string GenerateUniqueName(std::string_view baseName);`

- `GameObject::Helper` 정적 구조체 내부 함수.
- `baseName (i)` 형식의 고유한 이름을 생성해줍니다.
- 같은 이름의 오브젝트가 중복되지 않도록 자동으로 인덱스를 붙입니다.

---

## Find

`static std::weak_ptr<GameObject> Find(std::string_view name);`

- 특정 이름을 가진 `GameObject` 하나를 찾아 반환합니다.
- 동일한 이름이 여러 개 있을 경우, 어떤 것이 반환될지 보장하지 않습니다.
- 해당 오브젝트가 존재하지 않으면 `nullptr`이 반환됩니다.

---

## FindGameObjects

`static std::vector<std::weak_ptr<GameObject>> FindGameObjects(std::string_view name);`

- 같은 이름을 가진 모든 `GameObject`들을 반환합니다.
- 존재하지 않을 경우 빈 벡터를 반환합니다.

---

## FindGameObjectsWithTag

`static std::vector<std::weak_ptr<GameObject>> FindGameObjectsWithTag(std::wstring_view tag);`

- 특정 태그를 가진 모든 `GameObject`들을 반환합니다.
- 현재는 구현되지 않았으며, 빈 벡터를 반환합니다.

---

## FindWithTag

`static std::weak_ptr<GameObject> FindWithTag(std::wstring_view tag);`

- 특정 태그를 가진 `GameObject` 하나를 반환합니다.
- 구현되어 있지 않으며, 기본값은 `nullptr`입니다.

---

## Destroy

`static void Destroy(Component& component, float t = 0.f);`

`static void Destroy(Component* component, float t = 0.f);`

`static void Destroy(GameObject& gameObject, float t = 0.f);`

`static void Destroy(GameObject* gameObject, float t = 0.f);`

- 전달된 `Component` 또는 `GameObject`를 파괴합니다.
- `t` 값을 통해 지연 파괴 시간(초)을 설정할 수 있습니다.

---

## DontDestroyOnLoad

`static void DontDestroyOnLoad(GameObject& gameObject);`

`static void DontDestroyOnLoad(GameObject* gameObject);`

- 씬 전환 시 파괴되지 않고 유지되도록 `GameObject`를 등록합니다.
- 싱글턴 객체나 지속 오브젝트에 유용합니다.

---

## Instantiate

`static void Instantiate(GameObject& original);`

`static void Instantiate(GameObject* original);`

- 지정된 `GameObject`의 복사본을 현재 씬에 생성합니다.
- 프리팹처럼 복제해서 사용해야 하는 경우에 적합합니다.

---

## GetWeakPtr

`std::weak_ptr<GameObject> GetWeakPtr() const;`

- 해당 오브젝트의 `weak_ptr`을 반환합니다.
- 외부에서 객체 생명주기를 추적하고 싶을 때 사용합니다.

---

## GetScene

`Scene& GetScene();`

- 해당 오브젝트가 속한 씬 정보를 반환합니다.

---

## GetOwnerSceneName

`std::string_view GetOwnerSceneName();`

- 오브젝트가 소속된 씬의 이름을 반환합니다.
- 씬 이름을 기준으로 로직을 구현할 때 유용합니다.

---

## IsValid

`bool IsValid() const;`

- 오브젝트가 유효한 상태인지 확인합니다.
- 씬 정보가 존재하지 않으면 `false`를 반환합니다.

---

## GetInstanceID

`int GetInstanceID() const;`

- 런타임 중 부여된 고유한 인스턴스 ID를 반환합니다.
- 매번 실행 시 달라지므로 UUID 용도로는 적합하지 않습니다.

---

## SetActive

`void SetActive(bool value);`

- 오브젝트의 활성 상태(`ActiveSelf`)를 변경합니다.
- `false`로 설정하면 비활성화되어 업데이트 대상에서 제외됩니다.

---

## ToString

`std::string_view ToString();`

- 오브젝트의 이름을 문자열로 반환합니다.
- 주로 디버깅 또는 UI에서 사용됩니다.

---

## AddComponent

`template<IS_BASE_COMPONENT_C TComponent> TComponent& AddComponent();`

- 지정한 타입의 컴포넌트를 이 `GameObject`에 추가합니다.
- 타입은 컴포넌트 기반 조건을 만족해야 합니다.
- 추가 실패 시 디버그 중단됩니다.

---

## GetComponent

`template<IS_BASE_COMPONENT_C TComponent> TComponent* GetComponent() const;`

- 오브젝트에 부착된 `TComponent` 타입의 첫 컴포넌트를 찾아 반환합니다.
- 존재하지 않을 경우 `nullptr`을 반환합니다.

---

## GetComponentAtIndex

`template<IS_BASE_COMPONENT_C TComponent> TComponent* GetComponentAtIndex(size_t index) const;`

- 특정 인덱스에 위치한 컴포넌트를 주어진 타입으로 `dynamic_cast`하여 반환합니다.
- 타입 불일치나 인덱스 범위를 벗어날 경우 `nullptr`을 반환합니다.

---

## GetComponents

`template<IS_BASE_COMPONENT_C TComponent> std::vector<TComponent*> GetComponents() const;`

- 오브젝트에 부착된 특정 타입의 모든 컴포넌트를 반환합니다.
- 없을 경우 빈 벡터를 반환합니다.

---

## GetComponentCount

`size_t GetComponentCount() const;`

- 이 오브젝트에 부착된 전체 컴포넌트 수를 반환합니다.

---

## GetComponentIndex

`int GetComponentIndex(const Component* pComponent) const;`

- 주어진 컴포넌트가 오브젝트에 포함되어 있다면 해당 인덱스를 반환합니다.
- 존재하지 않을 경우 `1`을 반환합니다.

---

## operator bool

`operator bool();`

- 이 오브젝트가 `ActiveInHierarchy` 상태인지 여부를 반환합니다.
- 조건문에서 오브젝트 유효성을 확인할 때 사용할 수 있습니다.

---

## operator== / operator!=

- 포인터 비교로 오브젝트 간 동일성 여부를 확인합니다.

---

## ActiveInHierarchy

`PROPERTY(ActiveInHierarchy);`

- 부모까지 고려한 실제 활성 상태를 나타냅니다.
- 부모 중 하나라도 비활성화 되어 있으면 `false`가 됩니다.

---

## transform

`PROPERTY(transform);`

- 이 오브젝트의 `Transform` 정보를 반환합니다.
- 위치, 회전, 스케일 조작에 사용됩니다.

---

## ActiveSelf

`PROPERTY(ActiveSelf);`

- 이 오브젝트 자신의 로컬 활성 상태를 나타냅니다.
- 부모에 영향을 받지 않으며, 직접 `SetActive`로 조작할 수 있습니다.

---

## IsStatic

`PROPERTY(IsStatic);`

- 오브젝트가 정적인지를 나타냅니다.
- 정적인 오브젝트는 최적화 대상이 될 수 있습니다.

---

## Name

`PROPERTY(Name);`

- 오브젝트의 이름을 반환하거나 설정합니다.
- 이름 변경 시 내부적으로 `RenameGameObject`가 호출됩니다.

---

## PrefabInstance

`PROPERTY(PrefabInstance);`

- 이 오브젝트 또는 부모 중 하나가 프리팹 인스턴스인 경우, 해당 오브젝트를 반환합니다.
- 없다면 `nullptr`을 반환합니다.

---

## PrefabPath

`PROPERTY(PrefabPath);`

- 이 오브젝트가 참조 중인 프리팹의 경로를 반환합니다.
- 프리팹의 원본 파일 경로를 얻을 수 있습니다.

---

## IsPrefabInstance

`bool IsPrefabInstance();`

- 이 오브젝트가 프리팹 인스턴스인지 확인합니다.