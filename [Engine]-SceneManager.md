# Notion Page
[SceneManager(Notion)](https://toothsome-diplodocus-209.notion.site/SceneManager-250ce05559d580e48f6ef82a5733d6f4?source=copy_link)

# SceneManager

분류: EngineCore  
최종 편집 일시: 2025년 8월 15일 오후 4:50

# 개요

`ESceneManager`는 게임 엔진의 씬(Scene)과 게임 오브젝트(GameObject)의 생성, 소멸, 업데이트 등 전체 생명주기를 관리하는 핵심 싱글턴 클래스입니다. 씬의 로딩, 언로딩, 그리고 씬에 속한 모든 오브젝트들의 업데이트 루프(Awake, Start, Update 등)를 총괄합니다.

# 필요 이유

## 1. 중앙 집중식 관리

게임의 각 단계를 의미하는 `Scene`과 그 구성요소인 `GameObject`들을 하나의 관리자 클래스에서 통제함으로써, 복잡한 게임 월드의 상태를 일관성 있게 유지하고 관리할 수 있습니다.

## 2. 생명주기(Life Cycle) 추상화

개발자가 직접 `GameObject`의 `Update`, `Start` 등의 함수를 일일이 호출할 필요 없이, `ESceneManager`가 매 프레임 알아서 모든 활성화된 오브젝트의 생명주기 함수를 적절한 순서에 맞게 호출해줍니다. 이를 통해 개발자는 개별 오브젝트의 로직 구현에만 집중할 수 있습니다.

## 3. 씬(Scene) 전환 및 데이터 관리

`LoadScene`, `UnloadScene` 같은 기능을 통해 게임의 다른 스테이지나 레벨로 전환하는 과정을 관리합니다. 또한, 씬 파일(`.UmScene`)을 YAML 형식으로 직렬화/역직렬화하여 씬의 데이터를 저장하고 불러오는 역할을 수행합니다.

# 사용법

`ESceneManager`는 `UmSceneManager` 매크로를 통해 싱글턴 인스턴스에 쉽게 접근할 수 있습니다.

## 주요 프로퍼티 및 함수

### 씬(Scene) 관리

- **`LoadScene(sceneName, mode)`**: 씬을 로드합니다.
    - `sceneName` (string_view): 로드할 씬의 경로.
    - `mode` (LoadSceneMode): `SINGLE` (기존 씬 파괴 후 로드) 또는 `ADDITIVE` (기존 씬에 추가 로드).
    
    ```cpp
    UmSceneManager.LoadScene("Assets/Scenes/Level1.UmScene", LoadSceneMode::SINGLE);
    
    ```
    
- **`UnloadScene(sceneName)`**: `ADDITIVE`로 로드된 씬을 언로드합니다. 메인 씬은 언로드할 수 없습니다.
- **`GetMainScene()`**: 현재 기준이 되는 메인 씬(`Scene*`)을 반환합니다. `SINGLE` 모드로 마지막에 로드된 씬입니다.
- **`GetLoadedScenes()`**: 현재 로드된 모든 `Scene` 객체의 `std::vector<Scene*>`를 반환합니다.
- **`GetScenesMap()`**: 파일 시스템에서 인지하고 있는 모든 `Scene` 객체의 `std::unordered_map<File::Guid, Scene>`을 반환합니다.
- **`WriteSceneToFile(scene, outPath, isOverride)`**: `Scene` 객체의 현재 상태를 `.UmScene` 파일로 저장합니다.
- **`CreateEmptySceneAndLoad(name, outPath, loadEvent)`**: 비어있는 씬 파일을 생성하고 즉시 로드합니다.

### 게임 오브젝트(GameObject) 생명주기 및 탐색

`ESceneManager::Engine` 네임스페이스를 통해 제공되는 `static` 함수들입니다.

- **`FindGameObjectWithName(name)`**: 이름으로 게임 오브젝트 하나를 찾아 `weak_ptr`로 반환합니다.
- **`FindGameObjectsWithName(name)`**: 이름으로 모든 게임 오브젝트를 찾아 `vector<weak_ptr>`로 반환합니다.
- **`FindGameObjectWithTag(tag)`**: 태그로 게임 오브젝트 하나를 찾아 `weak_ptr`로 반환합니다.
- **`FindGameObjectsWithTag(tag)`**: 태그로 모든 게임 오브젝트를 찾아 `vector<weak_ptr>`로 반환합니다.
- **`DestroyObject(gameObject)`**: 게임 오브젝트를 파괴 대기열에 추가합니다. 실제 파괴는 지연되어 처리됩니다.
    
    ```cpp
    if (auto enemy = ESceneManager::Engine::FindGameObjectWithName("OldEnemy").lock()) {
        ESceneManager::Engine::DestroyObject(enemy.get());
    }
    
    ```
    
- **`SetGameObjectActive(pObject, value)`**: 게임 오브젝트의 활성화 상태(`activeSelf`)를 변경합니다. 비활성화된 오브젝트는 생명주기 함수가 호출되지 않습니다.
- **`DontDestroyOnLoadObject(gameObject)`**: 씬이 전환되어도 파괴되지 않는 오브젝트로 만듭니다. 해당 오브젝트는 "DontDestroyOnLoad"라는 특수 씬으로 소속이 변경됩니다.

### 기타 유틸리티

- **`GetMainCamera()`**: 현재 씬의 메인 카메라(`CameraComponent*`)를 반환합니다.
- **`SetSceneMainCamera(camera)`**: 메인 카메라를 지정합니다.
- **`GetInputSystem()`**: 씬 매니저가 소유한 `InputSystem` 객체의 참조를 반환합니다.

# 내부 구현

## 핵심 자료구조

`ESceneManager`는 다수의 컨테이너를 사용해 오브젝트의 상태를 관리합니다.

- **`_runtimeObjects`**: `std::vector<std::shared_ptr<GameObject>>`
    - 현재 씬에 존재하는 모든 게임 오브젝트의 포인터를 담는 핵심 컨테이너입니다.
    - `GameObject`의 `instanceID`가 이 벡터의 인덱스로 사용되어 O(1) 시간 복잡도로 오브젝트에 접근할 수 있습니다.
    - 오브젝트가 파괴되면 해당 인덱스는 `nullptr`로 설정되고, 벡터의 끝에서부터 `nullptr`들을 `pop_back`하여 정리합니다.
- **`_addGameObjectsQueue` / `_addComponentsQueue`**: `std::vector`
    - 프레임 중에 새로 생성된 게임 오브젝트와 컴포넌트를 임시로 보관하는 대기열입니다.
    - 매 프레임 `ObjectsAddRuntime` 함수가 호출될 때, 이 큐의 내용이 `_runtimeObjects`로 옮겨지고 `_waitAwakeVec`, `_waitStartVec`에 추가됩니다.
- **`_destroyObjectsQueue` / `_destroyComponentsQueue`**: `std::pair<std::unordered_set, std::vector>`
    - 파괴 대기 중인 오브젝트와 컴포넌트를 관리합니다. `std::unordered_set`은 중복 추가를 방지하고 빠른 탐색을 위해, `std::vector`는 순차 처리를 위해 사용됩니다.
    - 실제 파괴 로직은 `ObjectsDestroy` 함수에서 처리됩니다.

## 주요 Private 함수 상세

### `SceneUpdate()`

엔진의 메인 루프에서 매 프레임 호출되어 게임 월드를 진행시키는 가장 중요한 함수입니다. 아래의 함수들을 정해진 순서대로 호출하여 전체 생명주기를 관리합니다.

```cpp
// ESceneManager.cpp
void ESceneManager::SceneUpdate()
{
    ObjectsAddRuntime();      // 1. 오브젝트 추가
    SceneResourceManager::Engine::Update(ResourceManager);
    ObjectsOnEnable();        // 2. OnEnable 호출
    ObjectsAwake();           // 3. Awake 호출
    ObjectsStart();           // 4. Start 호출
    ObjectsInputUpdate();
    while (ETimeSystem::Engine::TimeSystemFixedUpdate())
    {
        ObjectsFixedUpdate(); // 5. FixedUpdate (물리)
    }
    ObjectsUpdate();          // 6. Update 호출
    ObjectsLateUpdate();      // 7. LateUpdate 호출
    ObjectsApplicationQuit();
    ObjectsOnDisable();       // 8. OnDisable 호출
    ObjectsDestroy();         // 9. 오브젝트 파괴
    ObjectsMatrixUpdate();
    ObjectsAddLoadScene();    // 10. 씬 로딩 처리
}

```

### `ObjectsAddRuntime()`

프레임 동안 생성된 게임 오브젝트와 컴포넌트들을 실제 게임 월드에 편입시키는 역할을 합니다.

```cpp
// ESceneManager.cpp
void ESceneManager::ObjectsAddRuntime()
{
    // 게임 오브젝트 추가
    for (auto& gameObject : _addGameObjectsQueue)
    {
        int id = gameObject->_instanceID;
        // _runtimeObjects 벡터 크기를 조절하고 instanceID 인덱스에 맞게 삽입
        if (_runtimeObjects.size() <= id)
        {
            _runtimeObjects.resize(id + 1);
        }
        _runtimeObjects[id] = gameObject;
        GameObject::Engine::UpdateActiveInHierarchy(gameObject.get());
    }

    // 컴포넌트 추가
    for (auto& [owner, component] : _addComponentsQueue)
    {
        if (owner.expired() == false)
        {
            // Awake, Start 호출 대기열에 추가
            if (_isPlay)
            {
                _waitAwakeVec.push_back(component);
                _waitStartVec.push_back(component);
            }
            component->UpdateEnableInHierarchy();
        }
    }

    _addGameObjectsQueue.clear();
    _addComponentsQueue.clear();
}

```

### `ObjectsDestroy()`

파괴 대기열에 있는 컴포넌트와 게임 오브젝트를 실제로 제거하는 함수입니다. `OnDestroy` 호출 중에도 안전하게 처리하기 위해 임시 벡터(`_destroyComponentsTemp`, `_destroyObjectTemp`)로 복사한 뒤 처리하는 방식을 사용합니다.

```cpp
// ESceneManager.cpp
void ESceneManager::ObjectsDestroy()
{
    // 컴포넌트 삭제
    auto& [destroyComponentSet, destroyComponentQueue] = _destroyComponentsQueue;
    _destroyComponentsTemp = destroyComponentQueue; // 임시 복사
    destroyComponentSet.clear();
    destroyComponentQueue.clear();

    for (auto& destroyComponent : _destroyComponentsTemp)
    {
        if (_isPlay)
        {
            destroyComponent->OnDestroy(); // OnDestroy 콜백 호출
        }
        // ... 컴포넌트를 소유한 게임 오브젝트의 _components 벡터에서 제거 ...
    }

    // 게임 오브젝트 삭제
    auto& [destroyObjectSet, destroyObjectQueue] = _destroyObjectsQueue;
    _destroyObjectTemp = destroyObjectQueue; // 임시 복사
    destroyObjectSet.clear();
    destroyObjectQueue.clear();

    for (auto& destroyObject : _destroyObjectTemp)
    {
        // ... 모든 자식 컴포넌트의 OnDestroy 호출 ...

        int instanceID = destroyObject->GetInstanceID();
        if (static_cast<size_t>(instanceID) < _runtimeObjects.size() && _runtimeObjects[instanceID])
        {
            std::shared_ptr<GameObject>& pObject = _runtimeObjects[instanceID];
            EraseGameObjectMap(pObject); // 이름 기반 맵에서 제거
            pObject.reset(); // shared_ptr 참조 카운트 감소 -> 소멸자 호출
        }
    }

    // ... 큐 초기화 ...
}

```

### `SerializeToYaml(scene)` / `DeserializeToYaml(node)`

씬의 내용을 `YAML` 형식으로 변환하거나 그 반대의 작업을 수행합니다.

```cpp
// ESceneManager.cpp
YAML::Node ESceneManager::SerializeToYaml(const Scene& scene)
{
    YAML::Node sceneNode;
    sceneNode["Guid"] = scene._guid.string();
    // ... SkyBox, IBL 등 씬 메타데이터 저장 ...

    // 씬에 속한 최상위(Root) 게임 오브젝트들을 가져와서 순회
    auto rootObjects = scene.GetRootGameObjects();
    for (auto& object : rootObjects)
    {
        // GameObjectFactory를 통해 재귀적으로 오브젝트를 YAML 노드로 직렬화
        YAML::Node objectNode = UmGameObjectFactory.SerializeToYaml(object.get(), true);
        sceneNode["GameObjects"].push_back(objectNode);
    }
    return sceneNode;
}

```