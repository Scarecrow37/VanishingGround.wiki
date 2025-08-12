# Notion Page
[GameObjectFactory (Notion)](https://toothsome-diplodocus-209.notion.site/GameObjectFactory-203ce05559d5805abdecf9fe8a885e4f?source=copy_link)

# GameObjectFactory

분류: EngineCore  
최종 편집 일시: 2025년 8월 12일 오전 10:32

# 1. 개요

`EGameObjectFactory`는 `GameObject`의 생성, 직렬화, 그리고 생명주기를 관리하는 핵심 클래스입니다. 특히 복잡한 프리팹(Prefab) 시스템을 담당하며, `GameObject`의 인스턴스화, 원본과의 연결, 프로퍼티 오버라이드(Override) 추적 등의 기능을 수행합니다.

또한, 모든 `GameObject`가 씬 내에서 고유한 ID를 갖도록 `InstanceID`를 발급하고 관리합니다.

# 2. 주요 개념 (아키텍처)

## 프리팹 시스템 (Prefab System)

팩토리의 가장 중요한 역할은 프리팹 시스템을 관리하는 것입니다.

- **직렬화 (`SerializeToYaml`)**: `GameObject`의 계층 구조 전체를 `.UmPrefab` 확장자를 가진 `YAML` 파일로 저장합니다.
- **역직렬화 (`DeserializeToYaml`, `DeserializeToGuid`)**: `YAML` 파일이나 GUID를 통해 프리팹 데이터를 읽어 `GameObject` 계층 구조를 씬에 그대로 복원합니다.
- **인스턴스 관리**: 원본 프리팹 파일이 변경되면, `OnFileModified` 이벤트를 통해 씬에 있는 모든 인스턴스에 변경 사항을 자동으로 적용(`ApplyPrefabInstanceChanges`)합니다.
- **오버라이드 추적**: 프리팹 인스턴스의 프로퍼티가 원본과 다르게 수정되면, `_prefabInstanceOverride` 맵에 해당 필드를 기록하여 오버라이드 상태를 추적합니다.

## 인스턴스 ID 관리 (Instance ID Management)

`InstanceIDManager`는 `SceneManager`가 `GameObject`의 생명주기를 효율적으로 관리하기 위한 핵심적인 시스템입니다.

- **사용 이유**: `SceneManager`는 빠른 순회를 위해 `std::vector`로 `GameObject` 목록을 관리합니다. 하지만 `vector`는 중간에 있는 원소를 삭제하는 비용이 매우 큽니다. `InstanceID`는 이 문제를 해결하기 위해 사용됩니다.
- **동작 방식**:
    1. `GameObject`가 파괴될 때, `vector`에서 실제로 제거(`erase`)하는 대신 해당 위치를 비워둡니다(예: `shared_ptr`를 `nullptr`로 설정).
    2. 파괴된 오브젝트의 `InstanceID`는 `InstanceIDManager`에 반납되어 재사용 목록에 들어갑니다.
    3. 새로운 `GameObject`가 생성될 때, `InstanceIDManager`는 재사용 목록에 있는 ID를 우선적으로 부여합니다.
    4. `SceneManager`는 이 ID를 `vector`의 인덱스로 사용하여 비어있는 위치에 새 `GameObject`를 추가합니다. 이를 통해 O(1)에 가까운 비용으로 '삭제'와 '추가'가 이루어집니다.
    5. 만약 `vector`의 마지막 요소가 비워지면, 비용이 없는 `pop_back()`을 통해 `vector`의 크기를 줄입니다.

이러한 '슬롯 재활용' 방식을 통해, `vector`의 빠른 순회 속도라는 장점은 유지하면서 중간 원소 삭제의 단점을 효과적으로 보완합니다.

# 3. 주요 API 및 사용법

## 정적(Static) 함수 (Engine 네임스페이스)

- **`const std::vector<std::string>& GetGameObjectKeys()`**
    - 팩토리에 등록된 모든 `GameObject` 타입의 클래스 이름 목록을 반환합니다.
- **`void RegisterFileEvents()`**
    - `.UmPrefab` 파일의 변경(생성, 수정, 삭제)을 감지할 수 있도록 팩토리를 파일 시스템 이벤트 구독자로 등록합니다.

## 멤버 함수

### 생성 및 소멸

- **`std::shared_ptr<GameObject> NewGameObject(std::string_view typeid_name, std::string_view name)`**
    - `typeid_name`에 해당하는 타입의 `GameObject`를 `name`으로 생성하고, 생명주기에 등록한 뒤 `shared_ptr`로 반환합니다.
- **`std::shared_ptr<GameObject> DeserializeToYaml(YAML::Node* gameObjectNode, ...)`**
    - `YAML` 노드로부터 `GameObject` 계층 구조를 역직렬화하여 씬에 생성합니다.
- **`std::shared_ptr<GameObject> DeserializeToGuid(const File::Guid& guid, ...)`**
    - 프리팹의 `GUID`를 이용해 해당 프리팹의 인스턴스를 씬에 생성합니다.

### 직렬화 및 파일 관리

- **`YAML::Node SerializeToYaml(GameObject* gameObject, bool onlyVaildObject = false)`**
    - `gameObject`와 그 자식들을 포함한 전체 계층 구조를 `YAML` 노드로 직렬화합니다.
- **`void WriteGameObjectFile(Transform* transform, std::string_view outPath)`**
    - `transform`에 해당하는 `GameObject`를 `.UmPrefab` 파일로 저장합니다.

### 프리팹 관리

- **`bool PackPrefab(GameObject* object, const File::Guid& guid)`**
    - 일반 `GameObject`를 프리팹 인스턴스로 만듭니다. `guid`를 통해 원본 프리팹과 연결됩니다.
- **`bool UnpackPrefab(GameObject* object)`**
    - 프리팹 인스턴스와 원본 프리팹의 연결을 끊어 일반 `GameObject`로 만듭니다.
- **`const std::vector<std::shared_ptr<GameObject>>* GetOriginPrefab(const File::Guid& guid)`**
    - `guid`에 해당하는 원본 프리팹의 `GameObject` 계층 구조를 반환합니다.
- **`bool IsOverrideField(void* pField, ...)`**: 해당 필드가 원본 프리팹과 다르게 수정되었는지 확인합니다.
- **`bool SetOverrideFlag(void* pField, ...)`**: 필드를 오버라이드 상태로 설정합니다.
- **`bool UnsetOverrideFlag(void* pField)`**: 필드의 오버라이드 상태를 해제(원본 값으로 복구)합니다.

# 4. 내부 구현 상세

## 프리팹 변경 사항 적용 (`ApplyPrefabInstanceChanges`)

원본 프리팹 파일이 수정되었을 때 호출되는 핵심 함수입니다.

```cpp
void EGameObjectFactory::ApplyPrefabInstanceChanges(const File::Guid& guid, YAML::Node& yaml)
{
    // 1. 이 프리팹을 사용하는 모든 인스턴스를 찾는다.
    auto findIter = _prefabInstanceList.find(guid);
    if (findIter != _prefabInstanceList.end())
    {
        // ... (유효하지 않은 인스턴스 정리) ...

        for (auto& gameObjectWptr : list)
        {
            auto gameObject = gameObjectWptr.lock();
            // 2. 현재 인스턴스의 상태를 YAML로 직렬화하여 오버라이드된 값을 백업한다.
            YAML::Node myYaml = SerializeToYaml(gameObject.get(), true);

            // 3. 수정된 프리팹 파일(yaml)과 백업된 인스턴스 정보(myYaml)를 이용해
            //    오버라이드 값을 유지한 새로운 GameObject 계층 구조를 생성한다.
            auto prefabObjects = MakeObjectsGraphToYaml(&yaml, true, &myYaml);

            // 4. 기존 인스턴스의 Transform 정보를 새 오브젝트에 이식하고,
            //    씬 매니저를 통해 기존 오브젝트와 새 오브젝트를 교체(Swap)한다.
            // ... (SwapPrefabInstance 호출 등) ...

            // 5. 교체가 완료되면 새 인스턴스를 다시 프리팹으로 Pack하여 연결을 유지한다.
            auto prefabRoot = prefabObjects.front().get();
            UmGameObjectFactory.UnpackPrefab(prefabRoot);
            UmGameObjectFactory.PackPrefab(prefabRoot, guid);
        }
    }
}

```

## YAML로부터 계층 구조 생성 (`MakeObjectsGraphToYaml`)

`YAML` 노드를 파싱하여 `GameObject`의 전체 계층 구조를 재귀적으로 생성하는 함수입니다.

```cpp
std::vector<std::shared_ptr<GameObject>> EGameObjectFactory::MakeObjectsGraphToYaml(YAML::Node* pObjectNode, bool useResource, YAML::Node* pSceneObjectNode)
{
    std::vector<std::shared_ptr<GameObject>> makeList;
    // ...

    // 1. YAML 노드 리스트를 순회
    for (auto node : nodes)
    {
        // ...
        // 2. 부모-자식 관계 파악을 위해 Transform 인덱스 정보 추출
        int parentIndex = transformNode["ParentIndex"].as<int>();

        // 3. 프리팹인지, 일반 오브젝트인지에 따라 적절한 방식으로 GameObject 생성
        //    - 프리팹의 자식인 경우, 미리 생성된 원본 프리팹의 자식 목록에서 가져옴
        //    - 원본 프리팹인 경우, _prefabObjectMap에서 찾아 복제
        //    - 일반 오브젝트인 경우, MakeGameObject로 새로 생성
        currObject = MakeGameObject(Type);
        // ...

        // 4. 부모-자식 관계 설정
        if (parentIndex != -1)
        {
            Transform* pParent = &transformParentLevelMap[parentIndex]->_transform;
            currObject->_transform.SetParentEx(pParent, false, false);
        }

        // 5. 각 GameObject의 컴포넌트들도 재귀적으로 생성 및 데이터 복원
        for (auto componentNode : componentNodes)
        {
            // ComponentFactory를 통해 컴포넌트 생성 및 데이터 복원
            UmComponentFactory.AddComponentToYamlLifeCycle(currObject.get(), &currComponentNode);
            // ... (오버라이드 플래그 파싱) ...
        }
        makeList.push_back(currObject);
    }
    // ...
    return makeList;
}

```

# 편집 기록

## 25-08-12

- 편집 기록 추가
- 문서 가독성 개선