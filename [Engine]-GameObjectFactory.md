# Notion Page
[GameObjectFactory (Notion)](https://toothsome-diplodocus-209.notion.site/GameObjectFactory-203ce05559d5805abdecf9fe8a885e4f?source=copy_link)

# GameObjectFactory

분류: EngineCore  
최종 편집 일시: 2025년 5월 31일 오전 4:18

# GameObjectFactory

게임 오브젝트의 생성, 초기화, 파괴, 직렬화 및 역직렬화를 담당합니다.

또한 에디터에서 프리팹 오브젝트들의 추적 및 관리를 하며, 프리팹 오버라이딩시 참조하는 인스턴스들을 갱신해줍니다.

Instance ID를 관리하며 Instance ID가 SceneManager에서 실행중인 오브젝트들의 배열 Index가 됩니다.

# public

## NewGameObject

지정된 타입 이름(`typeid().name()`)에 해당하는 게임 오브젝트를 생성하여 반환합니다.

생성된 오브젝트는 자동으로 씬에 등록되며, 내부적으로 `MakeGameObject` 및 `ResetGameObject`를 호출하여 초기화됩니다.

- `typeid_name`: 생성할 오브젝트 타입 이름
- `name`: 생성할 오브젝트 이름

---

## SerializeToYaml

지정한 `GameObject`를 YAML 포맷으로 직렬화합니다.

이 포맷은 프리팹 저장 또는 씬 저장 시 사용되며, 컴포넌트와 트랜스폼 등의 Reflect된 필드를 포함합니다.

- `gameObject`: 직렬화할 대상 오브젝트 포인터

---

## DeserializeToYaml

YAML 데이터로부터 `GameObject`를 생성합니다.

이때 오브젝트는 씬에 자동으로 추가되며, 내부적으로 `MakeGameObjectToYaml`과 초기화 함수들이 호출됩니다.

- `gameObjectNode`: YAML 데이터 노드

---

## DeserializeToGuid

GUID에 해당하는 프리팹 파일을 로드하고, 해당 프리팹을 인스턴스화한 게임 오브젝트를 생성합니다.

생성된 오브젝트는 씬에 자동 등록됩니다.

- `guid`: 불러올 프리팹의 GUID

---

## DeserializeToSceneObject

씬 저장 데이터에서 하나의 오브젝트에 해당하는 YAML 노드 정보를 기반으로 오브젝트를 생성합니다.

주로 씬을 로딩할 때 사용됩니다.

- `sceneObjectsNode`: YAML 노드 (씬 오브젝트 정보)

---

## WriteGameObjectFile

지정한 `Transform`을 기준으로 게임 오브젝트를 프리팹 파일(`.UmPrefab`)로 저장합니다.

이 과정에서 하위 자식 오브젝트들도 함께 저장되며, 파일 시스템의 루트 경로를 기준으로 저장됩니다.

- `transform`: 저장 기준이 될 루트 트랜스폼
- `outPath`: 출력 파일 경로

---

## PackPrefab

게임 오브젝트를 프리팹으로 변환합니다.

변환 시 오브젝트를 참조하는 프리팹 원본 데이터가 내부적으로 저장되며, GUID를 기반으로 저장됩니다.

- `object`: 프리팹으로 만들 오브젝트
- `guid`: 해당 프리팹의 GUID

---

## GetOriginPrefab

프리팹의 GUID를 통해 프리팹 원본 객체 리스트를 가져옵니다.

이 리스트는 계층 구조를 BFS 순으로 정렬한 형태입니다.

- `guid`: 프리팹 GUID

반환 값은 `std::vector<std::shared_ptr<GameObject>>*`이며, 실패 시 `nullptr` 반환

---

## UnpackPrefab

프리팹 인스턴스를 일반 게임 오브젝트로 해제합니다.

프리팹과의 연결을 끊고, 일반 객체로 전환하여 오버라이드 추적도 제거됩니다.

- `object`: 언팩할 오브젝트

---

## IsOverrideField

특정 필드(멤버 변수)가 프리팹 인스턴스에서 오버라이드되었는지 여부를 확인합니다.

주로 인스펙터에서 값이 기본 프리팹과 다를 때 사용합니다.

- `pField`: 확인할 멤버 변수 주소

---

## SetOverrideFlag

특정 필드를 오버라이드 상태로 설정합니다.

프리팹 인스턴스가 해당 값을 사용자 정의로 변경했다는 표시를 남깁니다.

- `pField`: 오버라이드로 설정할 멤버 변수 주소

---

## UnsetOverrideFlag

특정 필드의 오버라이드 상태를 제거합니다.

프리팹 기본값으로 복원된 경우나 오버라이드 추적을 초기화할 때 사용합니다.

- `pField`: 오버라이드 상태를 제거할 필드 주소

---

## Engine::GetGameObjectKeys

팩토리에 등록된 모든 게임 오브젝트의 typeid 키를 반환합니다.

주로 인스펙터 UI에 오브젝트 목록을 보여줄 때 사용됩니다.

---

## Engine::RegisterFileEvents

Prefab 관련 파일 이벤트(등록, 변경, 삭제 등)를 감지하기 위해 `FileEventSubscriber`에 등록합니다.

에디터나 런타임 도중 프리팹 변경에 자동으로 대응하도록 설정합니다.

---

## InstanceIDManager::CreateInstanceID

새로운 게임 오브젝트를 위한 고유 Instance ID를 생성합니다.

동시에 중복되지 않도록 내부 상태를 갱신합니다.

---

## InstanceIDManager::ReturnInstanceID

삭제된 게임 오브젝트의 Instance ID를 재활용 가능하도록 반환합니다.

ID 재사용을 통해 ID 공간을 절약합니다.