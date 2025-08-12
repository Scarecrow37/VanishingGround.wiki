# Notion Page
[GameObject (Notion)](https://toothsome-diplodocus-209.notion.site/GameObject-1c1ce05559d58041b865d2d09d10bc8b?pvs=4)

# GameObject

분류: GameCore  
최종 편집 일시: 2025년 8월 12일 오전 10:16

# 목차

# 1. 개요

`GameObject`는 게임 씬(Scene)의 기반이 되는 컨테이너입니다. 유니티 엔진의 게임오브젝트를 참고해 설계되었으며, 씬에 존재하는 캐릭터, 아이템, 배경, 시스템 매니저 등 모든 개체는 `GameObject`에 해당합니다.

오브젝트는 각 오브젝트의 씬 그래프(Scene Graph)를 표현할 수 있는 `Transform` 클래스를 멤버 변수로 반드시 포함하며, `std::vector`를 통해 컴포넌트들을 관리합니다. 이를 통해 다양한 기능을 수행하는 컨테이너 역할을 합니다.

게임 오브젝트의 생성은 `GameObjectFactory` 클래스에서 관리하며, 생성된 오브젝트는 `SceneManager`가 관리하여 실질적인 게임 루프가 실행되도록 합니다.

# 2. 설계 방식

유니티 방식의 오브젝트와 컴포넌트 구조를 선택한 이유는 다음과 같습니다.

1. **명확한 기능 분리**: `GameObject`는 순수하게 컴포넌트를 담는 컨테이너 역할만 하고, 모든 기능과 로직은 `Component`가 담당하도록 하여 역할을 명확히 분리했습니다.
2. **소통 강화**: 유니티 엔진의 용어와 구조를 참고하여, 타 파트와의 협업 시 더 원활하게 소통하고 공통된 이해를 기반으로 개발하기 위함입니다.

## 언리얼(Actor) vs 유니티(GameObject)

| 항목 | Unity - GameObject | Unreal Engine - Actor |
| --- | --- | --- |
| **기본 클래스** | `GameObject` | `AActor` |
| **컴포넌트 시스템** | 컴포넌트 기반 구조 (모든 기능은 컴포넌트로 확장) | 컴포넌트 기반 구조지만 기본 Actor에도 여러 기능 포함 |
| **Transform** | GameObject당 하나의 `Transform` 이 위치/회전/스케일 담당 | `RootComponent`가 위치/회전/스케일 담당 |
- **유니티 방식**: `GameObject`는 컴포넌트를 담는 컨테이너 역할에 집중합니다. `Transform`을 통해 계층 구조를 표현하며, 재사용 가능한 `Component`가 실질적인 기능과 생명주기를 담당합니다.
- **언리얼 방식**: `AActor`는 레벨에 배치 가능한 오브젝트 자체를 의미하며, 기본적으로 다양한 기능을 포함하고 있습니다. `Component`끼리 계층 구조를 형성할 수 있는 등 더 복잡한 구조를 가집니다.

# 3. 주요 개념

## 트랜스폼 계층 구조 (Transform Hierarchy)

`GameObject`들은 `Transform` 컴포넌트를 통해 부모-자식 관계를 맺어 계층 구조를 형성할 수 있습니다.

- **부모-자식 관계**: 자식 오브젝트는 부모 오브젝트의 `Transform`에 상대적인 위치, 회전, 크기를 가집니다. 부모가 움직이면 자식도 함께 따라 움직입니다.
- **활성화 상태 전파 (`ActiveInHierarchy`)**: 부모 `GameObject`가 비활성화(`ActiveSelf = false`)되면, 그 자식들은 자신의 `ActiveSelf` 상태와 관계없이 모두 비활성화 상태(`ActiveInHierarchy = false`)가 됩니다.

## 프리팹 (Prefab)

프리팹은 `GameObject`의 계층 구조, 컴포넌트, 프로퍼티 설정 등을 재사용 가능한 에셋으로 만들어 둔 것입니다.

- **원본과 인스턴스**: 프로젝트에 저장된 프리팹 파일을 '원본'이라 하고, 이 원본을 씬에 배치한 것을 '인스턴스'라고 합니다.
- **GUID 참조**: `GameObject`는 `_prefabGuid` 멤버를 통해 자신이 어떤 원본 프리팹으로부터 생성된 인스턴스인지 추적합니다.
- **오버라이드(Override)**: 씬에 배치된 인스턴스의 특정 프로퍼티만 원본과 다르게 수정할 수 있습니다.

# 4. 주요 API 및 사용법

## 정적(Static) 함수

- **`GameObject* Instantiate(GameObject& original)`**
    - `original` 게임 오브젝트를 복제하여 씬에 새로운 인스턴스를 생성합니다.
- **`void Destroy(GameObject& gameObject, float t = 0.f)`**
    - `gameObject`를 씬에서 파괴합니다. `t`초 만큼의 지연 시간을 줄 수 있습니다.
- **`std::weak_ptr<GameObject> Find(std::string_view name)`**
    - 씬에서 `name`과 일치하는 `GameObject`를 찾아 반환합니다.
- **`std::vector<std::weak_ptr<GameObject>> FindGameObjectsWithTag(std::string_view tag)`**
    - `tag`를 가진 모든 `GameObject`를 찾아 배열로 반환합니다.
- **`void DontDestroyOnLoad(GameObject& gameObject)`**
    - 다른 씬이 로드되더라도 `gameObject`가 파괴되지 않도록 설정합니다.

## 멤버 함수 및 프로퍼티

### 상태 및 정보

- **`transform`** (`Transform&`, 읽기 전용): `GameObject`의 `Transform` 컴포넌트.
- **`Name`** (`const std::string&`): `GameObject`의 이름.
- **`ActiveSelf`** (`bool`): `GameObject` 자체의 활성화 상태.
- **`ActiveInHierarchy`** (`bool`, 읽기 전용): 계층 구조를 포함한 최종 활성화 상태.
- **`SetActive(bool value)`**: `ActiveSelf` 상태를 변경합니다.
- **`GetInstanceID()`**: 씬 내에서 부여된 고유한 ID를 반환합니다 (런타임 중에만 유효).
- **`GetScene()`**: 이 `GameObject`가 속한 `Scene`의 참조를 반환합니다.
- **`IsValid()`**: 이 `GameObject`가 유효한 상태인지(씬에 속해 있고 ID가 있는지) 확인합니다.
- **`GetWeakPtr()`**: `GameObject`의 `weak_ptr`을 반환하여 순환 참조를 방지합니다.

### 컴포넌트 관련

- **`AddComponent<T>()`**: `T` 타입의 컴포넌트를 새로 추가하고 참조를 반환합니다.
- **`GetComponent<T>()`**: `T` 타입의 컴포G넌트를 찾아 포인터를 반환합니다.
- **`GetComponents<T>()`**: `T` 타입 및 `T`를 상속하는 모든 컴포넌트를 찾아 배열로 반환합니다.
- **`GetComponentAtIndex<T>(size_t index)`**: `index`에 해당하는 컴포넌트를 `T`타입으로 캐스팅하여 반환합니다.
- **`GetComponentCount()`**: 부착된 컴포넌트의 총 개수를 반환합니다.

### 태그 관련

- **`AddTag(string_view tag)`**: `GameObject`에 태그를 추가합니다.
- **`RemoveTag(string_view tag)`**: `GameObject`에서 태그를 제거합니다.
- **`CompareTag(std::string_view tag)`**: `GameObject`가 해당 `tag`를 가졌는지 확인합니다.

## 사용 예시

```cpp
// 1. "Player"라는 이름으로 새로운 게임 오브젝트 생성
std::shared_ptr<GameObject> playerObject = NewGameObject("Player");

// 2. 컴포넌트 추가
PlayerController& controller = playerObject->AddComponent<PlayerController>("Player");

// 3. 프로퍼티 설정
playerObject->AddTag("Player");

// 4. 씬에서 다른 오브젝트 찾기
std::weak_ptr<GameObject> enemyObject = GameObject::Find("Enemy_Orc");
if(auto enemy = enemyObject.lock())
{
    // 5. 찾은 오브젝트의 컴포넌트 가져오기
    EnemyAI* ai = enemy->GetComponent<EnemyAI>();
    if(ai)
    {
        ai->SetTarget(playerObject.get());
    }
}
```

# 5. 내부 구현 상세

## 컴포넌트 관리

`GameObject`는 `std::vector<std::shared_ptr<Component>> _components` 멤버를 통해 자신의 컴포넌트 목록을 관리합니다.

- **`AddComponent<T>()`**
    - `ComponentFactory`에 컴포넌트 생성을 요청하고, 반환된 컴포넌트를 `_components` 벡터에 추가한 뒤, 생명주기 매니저에 등록하는 과정을 거칩니다.
    
    ```cpp
    template<IS_BASE_COMPONENT_C TComponent>
    inline TComponent& GameObject::AddComponent()
    {
        // 1. 전역 ComponentFactory에 접근
        EComponentFactory& factory = Global::engineCore->ComponentFactory;
        // 2. 팩토리에 typeid 이름을 넘겨 컴포넌트 생성 및 오브젝트에 부착 요청
        Component* component = factory.AddComponentToObject(this, typeid(TComponent).name());
        // 3. 생성된 컴포넌트를 실제 타입으로 캐스팅하여 반환
        return static_cast<TComponent&>(*component);
    }
    
    ```
    
- **`GetComponent<T>()`**
    - `_components` 벡터를 순회하며 `typeid`를 이용해 타입이 일치하는 첫 번째 컴포넌트를 찾아 반환합니다. `dynamic_cast`보다 성능상 이점이 있습니다.
    
    ```cpp
    template<IS_BASE_COMPONENT_C TComponent>
    inline TComponent* GameObject::GetComponent() const
    {
        TComponent* result = nullptr;
        // 1. _components 벡터를 순회
        for (auto& component : _components)
        {
            if (nullptr != component)
            {
                // 2. typeid로 타입이 정확히 일치하는지 확인
                if (typeid(TComponent) == typeid(*component))
                {
                    result = static_cast<TComponent*>(component.get());
                    break; // 첫 번째로 찾은 컴포넌트만 반환
                }
            }
        }
        return result;
    }
    
    ```
    

## 활성화 상태 관리 (`ActiveInHierarchy`)

`GameObject`의 최종 활성화 상태는 `Engine::UpdateActiveInHierarchy` 함수를 통해 관리됩니다.

- `GameObject::SetActive(bool)`가 호출되면, `ESceneManager`는 해당 `GameObject`와 그 모든 자식들을 순회(`Transform::ForeachBFS`)하며 `_activeInHierarchy` 상태를 재귀적으로 갱신합니다.
- 각 `GameObject`의 최종 활성화 상태는 **부모의 최종 활성화 상태**와 **자신의 `ActiveSelf` 상태**를 AND 연산하여 결정됩니다.
- `_activeInHierarchy` 상태가 변경되면, 해당 `GameObject`에 속한 모든 컴포넌트의 `UpdateEnableInHierarchy()` 함수가 호출되어 컴포넌트의 활성화 상태도 함께 갱신됩니다.

```cpp
void GameObject::Engine::UpdateActiveInHierarchy(GameObject* obj)
{
    // Transform을 기준으로 자신과 모든 자식을 순회 (BFS)
    Transform::ForeachBFS(obj->_transform, [](Transform* currTr)
    {
        GameObject* curr = &currTr->gameObject;
        Transform* parent = currTr->Parent;

        // 부모가 비활성화 상태이면 자식도 무조건 비활성화
        bool parentActiveInHierarchy = 
        parent ? parent->gameObject->_activeInHierarchy : true;
        
        bool prevActive = curr->_activeInHierarchy;
        // 최종 활성화 상태 계산
        bool currActive = 
        parentActiveInHierarchy && curr->ReflectFields->_activeSelf && curr->IsValid();

        if (prevActive != currActive)
        {
            curr->_activeInHierarchy = currActive;

            // 컴포넌트들의 활성화 상태도 함께 갱신
            for (auto& component : curr->_components)
            {
                component->UpdateEnableInHierarchy();
            }
        }
    });
}

```

# 6. 편집 기록

## 25-08-12

- 편집 기록 추가
- 문서 가독성 개선