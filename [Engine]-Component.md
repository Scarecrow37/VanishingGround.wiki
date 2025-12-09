# Notion Page
[Component(Notion)](https://toothsome-diplodocus-209.notion.site/Component-1c1ce05559d580619e43e44bb878267d?pvs=4)

# Component

분류: GameCore  
최종 편집 일시: 2025년 12월 09일 오후 03:12

# 1. 개요

`Component`는 게임 오브젝트(`GameObject`)에 부착되어 특정 기능이나 로직을 부여하는 기본 단위입니다. 모든 컴포넌트는 `Component` 클래스를 상속받아 만들어지며, 자체적인 생명주기(Lifecycle)와 프로퍼티를 가집니다.

이 클래스는 추상 클래스(`abstract`)이므로 직접 인스턴스화할 수 없으며, 항상 특정 기능을 구현한 자식 클래스를 통해 사용해야 합니다.

- [**`ReflectSerializer`**](https://www.notion.so/ReflectHelper-1d0ce05559d580169ad1dd98195d0314?pvs=21): 리플렉션과 직렬화를 위한 기반 클래스로, 에디터에서 컴포넌트의 프로퍼티(`PROPERTY`)를 자동으로 표시하고 저장/로드하는 기능을 제공합니다.
- [**`ITimeInvoker`**](https://www.notion.so/TimeSystem-203ce05559d58060b699f9ffc93b5648?pvs=21): 시간 기반의 이벤트(예: N초 후에 함수 실행)를 등록하고 관리하는 인터페이스입니다.

# 2. 컴포넌트 DLL

컨텐츠 코드의 생산성을 위해 모든 컴포넌트 코드는 DLL 프로젝트에서 빌드됩니다. DLL 로드 및 컴포넌트 생성 관리는 `ComponentFactory` 클래스에서 맡고 있으며, 스크립트와 DLL 모두 같은 엔진 정적 라이브러리를 참조합니다.

따라서 다음과 같은 제약이 있습니다.

## 1. shared_ptr의 dll heap 참조 문제

컴포넌트에서 생성한 `std::shared_ptr` 객체를 exe 메모리 영역에서 참조하면 안 됩니다. DLL 힙 메모리 레이아웃이 DLL이 언로드될때 파괴되기 때문에 exe에서 참조하고 있던 dll heap이 손상되어 프로그램이 중단됩니다.

## 2. 전역 변수 메모리 영역 분리 문제

dll에서도 사용하는 엔진 시스템은 `UmCore`를 통해 접근해야합니다. dll에서는 초기화 함수로 공유받는 `EngineCores` 객체를 공유해서 접근해야 하기 때문에 exe의 전역변수 메모리에 접근 불가능합니다.

# 3. 주요 특징

## 컴포넌트 타입 (Component::TYPE)

컴포넌트는 생성 시 타입을 지정받으며, 이는 엔진 내부에서 컴포넌트를 분류하고 최적화하는 데 사용됩니다.

- `GENERIC`: 일반적인 로직 컴포넌트
- `MESH`: 렌더링을 담당하는 메쉬 관련 컴포넌트
- `LIGHT`: 조명 효과를 위한 컴포넌트
- `CAMERA`: 씬을 렌더링하는 카메라 컴포넌트
- `UI`: 사용자 인터페이스 관련 컴포넌트

## MissingComponent

`MissingComponent`는 스크립트나 DLL이 로드되지 않아 원본 컴포넌트를 찾을 수 없을 때 이를 대체하는 특수한 컴포넌트입니다. 원본 컴포넌트의 이름(`typeName`)과 데이터(`reflectData`)를 보존하여, 나중에 원본을 다시 찾았을 때 데이터를 복구할 수 있도록 합니다.

# 4. 생명주기 (Lifecycle)

`Component`는 Unity의 실행 순서를 참고한 자체적인 생명주기(Lifecycle)를 가집니다. 특정 이벤트가 발생하면 정해진 순서에 따라 가상 함수들이 호출됩니다. 컴포넌트의 로직은 이 함수들을 재정의(override)하여 작성합니다.

![](https://raw.githubusercontent.com/Scarecrow37/VanishingGround/refs/heads/main/Diagram/ComponentLifeCycleFlowchart.drawio.svg)

- **`Reset()`**: 컴포넌트가 `GameObject`에 추가된 직후 1회 호출됩니다. (에디터/런타임 모두)
- **`Added()`**: 컴포넌트가 실제로 라이프사이클에 추가되기 직전에 1회 호출됩니다. (에디터/런타임 모두)
- **`Awake()`**: 씬이 시작될 때, `Start()`보다 먼저 호출됩니다. 오브젝트가 비활성화 상태이면 활성화될 때까지 호출이 지연됩니다.
- **`OnEnable()`**: 컴포넌트(또는 `GameObject`)가 활성화될 때마다 호출됩니다.
- **`Start()`**: 첫 `Update`가 호출되기 직전에 1회 호출됩니다.
- **`FixedUpdate()`**: 물리 업데이트 등 고정된 시간 간격으로 호출됩니다. 프레임 속도에 따라 한 프레임에 여러 번 호출되거나 호출되지 않을 수 있습니다.
- **`Update()`**: 매 프레임마다 호출됩니다. 게임의 주요 로직을 여기에 작성합니다.
- **`LateUpdate()`**: 모든 컴포넌트의 `Update`가 끝난 후 호출됩니다. (주로 카메라 이동 등 후처리 로직에 사용)
- **`OnDisable()`**: 컴포넌트(또는 `GameObject`)가 비활성화될 때마다 호출됩니다.
- **`OnDestroy()`**: 컴포넌트가 파괴되기 직전에 호출됩니다.
- **`OnApplicationQuit()`**: 애플리케이션이 종료될 때 호출됩니다.

# 5. 주요 API 및 사용법

## 프로퍼티 (Properties)

`PROPERTY` 매크로를 통해 선언된 변수들은 외부(특히 에디터)에 노출되어 쉽게 접근하고 수정할 수 있습니다.

- **`gameObject`** (`GameObject&`, 읽기 전용): 이 컴포넌트가 부착된 게임 오브젝트.
- **`transform`** (`Transform&`, 읽기 전용): 게임 오브젝트의 `Transform` 컴포넌트. 모든 오브젝트는 `Transform`을 가집니다.
- **`Enable`** (`bool`): 컴포넌트의 활성화 여부. `false`로 설정하면 `Update` 등 대부분의 생명주기 함수가 호출되지 않습니다.
- **`EnableInHierarchy`** (`bool`, 읽기 전용): 상위 `GameObject`의 활성화 상태까지 모두 고려된 최종 활성화 여부.

## 주요 멤버 함수

- **`std::weak_ptr<Component> GetWeakPtr() const`**: 컴포넌트 자신의 `weak_ptr`을 반환합니다. 순환 참조를 방지하는 데 유용합니다.
- **`ClassName()`**: 컴포넌트의 C++ 클래스 이름을 반환합니다.
- **`GetType()`**: 컴포넌트의 `TYPE` (e.g., `MESH`, `CAMERA`)을 반환합니다.
- **`AddComponent<T>()`**: `gameObject`에 새로운 컴포넌트를 추가합니다.
- **`GetComponent<T>()`**: `gameObject`에서 `T` 타입의 컴포넌트를 찾아 반환합니다. 없으면 `nullptr`를 반환합니다.

## 사용 예시 (커스텀 컴포넌트 작성)

```cpp
// PlayerController.h
#pragma once
#include "Component.h" // Component.h를 반드시 인클루드

class PlayerController : public Component
{
public:
    PlayerController();
    virtual ~PlayerController() = default;

protected:
    // 생명주기 함수 재정의
    virtual void Start() override;
    virtual void Update() override;

private:
    float _speed = 10.0f;
};

// PlayerController.cpp
#include "pch.h"
#include "PlayerController.h"
#include "Transform.h" // Transform을 사용하기 위해 인클루드

PlayerController::PlayerController()
    : Component(Component::TYPE::GENERIC) // 부모 생성자 호출
{
}

void PlayerController::Start()
{
    // 컴포넌트가 시작될 때 transform의 위치를 초기화
    transform.SetLocalPosition(Vector3(0, 0, 0));
}

void PlayerController::Update()
{
    // 매 프레임마다 위쪽으로 10의 속도로 이동
    Vector3 currentPos = transform.GetLocalPosition();
    currentPos.y += _speed * UmTime.DeltaTime(); // 전역 매니저를 통해 DeltaTime 사용
    transform.SetLocalPosition(currentPos);

    // 스페이스바를 누르면 내 게임오브젝트에서 다른 컴포넌트 찾기
    if (UmInput.GetKeyDown(DIK_SPACE))
    {
        OtherComponent* other = GetComponent<OtherComponent>();
        if(other)
        {
            other->DoSomething();
        }
    }
}

```

# 수정 내역

### 25-05-28

- 문서 추가
- Life caycle virtual function 추가
- public 추가

### 25-08-11

- 문서 가독성 개선

### 25-12-09

- Added() 함수 내용 추가