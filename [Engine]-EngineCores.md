# Notion Page
[EngineCores(Notion)](https://toothsome-diplodocus-209.notion.site/EngineCores-250ce05559d58043bbdcde12e15abd9c?source=copy_link)

# EngineCores

분류: EngineCore  
최종 편집 일시: 2025년 8월 15일 오후 5:17

# EngineCores

## 개요

`EngineCores`는 엔진의 모든 핵심 시스템(Time, SceneManager, Logger, FileSystem, Graphics 등)을 멤버로 소유하고 관리하는 중앙 허브 클래스입니다. 엔진이 시작될 때 생성되어 각 모듈을 초기화하고, 엔진이 종료될 때 소멸되면서 모든 모듈을 정리하는 역할을 합니다. `SafeEngineCoresPtr` 래퍼 클래스와 `Global::engineCore` 전역 변수를 통해 엔진의 어느 곳에서나 안전하게 접근할 수 있습니다.

## 필요 이유

### 1. DLL 핫 리로드(Hot Reload) 지원

`EngineCores`의 가장 핵심적인 설계 목표는 **엔진의 코어 기능과 게임 컨텐츠 로직을 분리**하여 런타임에 코드를 다시 로드하는 '핫 리로드'를 가능하게 하는 것입니다.

- **아키텍처**: 엔진의 핵심 기능(렌더링, 파일 시스템 등)은 실행 파일(EXE)에 포함되고, 게임플레이와 관련된 로직(플레이어 움직임, UI 스크립트 등)은 별도의 `GameScripts.dll` 파일로 빌드됩니다.
- **안정적인 브릿지**: `EngineCores`는 실행 파일 내에 존재하며 메모리 주소가 바뀌지 않는 안정적인 객체입니다. `Global::engineCore` 전역 포인터는 DLL과 EXE가 서로의 기능을 호출하기 위한 약속된 통로, 즉 **API 브릿지** 역할을 수행합니다.
- **개발 속도 향상**: 이 구조 덕분에 개발자는 게임 로직(DLL)만 새로 컴파일하고, 엔진을 재시작할 필요 없이 런타임에 DLL을 다시 로드하여 변경사항을 즉시 확인할 수 있습니다. 이는 개발 반복(iteration) 속도를 극적으로 향상시킵니다.

### 2. 중앙 집중식 모듈 관리

엔진을 구성하는 수많은 하위 시스템(모듈)들은 서로 복잡한 의존성을 가집니다. `EngineCores`는 이 모든 모듈의 인스턴스를 한 곳에서 소유함으로써, 모듈들의 생성 및 소멸 순서를 명확하게 제어하고 관리할 수 있습니다. 이는 엔진의 안정적인 초기화 및 종료를 보장합니다.

### 3. 전역 접근점 제공 (Service Locator 패턴)

`Global::engineCore`라는 전역 변수를 통해, 엔진의 어떤 코드에서든 `SceneManager`, `FileSystem` 등 핵심 모듈에 쉽게 접근할 수 있습니다. 이는 모듈들을 일일이 `Get()` 함수로 가져오거나 포인터로 전달할 필요 없이 편리하게 사용할 수 있도록 돕는 일종의 서비스 로케이터(Service Locator) 역할을 합니다.

## 사용법

### 엔진 코어 생성 및 소멸

엔진의 메인(WinMain) 함수 등 가장 최상위 레벨에서 `Application` 객체가 생성된 후, `Engine`의 생명주기를 관리하는 클래스에서 다음과 같이 호출합니다.

```cpp
// 엔진 시작 시
SafeEngineCoresPtr::Engine::CreateEngineCores();

// 엔진 종료 시
SafeEngineCoresPtr::Engine::DestroyEngineCores();

```

### 핵심 모듈 접근

`EngineCores`의 가장 주된 사용법은 `Global::engineCore` 또는 미리 정의된 매크로를 통해 각 핵심 모듈에 접근하는 것입니다.

```cpp
// 매크로를 사용하여 각 모듈에 접근
UmSceneManager.LoadScene("MyScene.UmScene");
UmLogger.Log(LogLevel::LEVEL_INFO, "Scene loaded!");
float deltaTime = UmTime.GetDeltaTime();
```

## 내부 구현

### DLL 핫 리로드와 ComponentFactory

`EngineCores`의 핵심 역할은 `EComponentFactory`를 통해 DLL 핫 리로드 아키텍처를 완성하는 것입니다.

1. **DLL 로드**: `EComponentFactory::InitalizeComponentFactory` 함수는 `GameScripts.dll`을 `LoadLibraryW`를 통해 메모리에 로드합니다.
2. **함수 포인터 추출**: 로드된 DLL에서 `GetProcAddress`를 사용하여 컴포넌트를 생성하는 `New...` 함수들의 주소를 가져와 `_newScriptsFunctionMap`에 저장합니다.
3. **엔진 API 주입**: DLL의 `InitalizeUmrealScript` 함수를 호출하면서, `Global::engineCore` 포인터를 DLL에 전달합니다. 이를 통해 DLL 내부 코드에서도 `UmSceneManager` 같은 엔진 기능에 접근할 수 있게 됩니다.
4. **컴포넌트 생성**: 게임 로직에서 특정 컴포넌트(예: `PlayerController`) 생성을 요청하면, `UmComponentFactory.NewComponent("PlayerController")`가 호출됩니다. `ComponentFactory`는 맵에 저장해둔 함수 포인터를 통해 DLL 내부의 `new PlayerController()` 코드를 실행하여 인스턴스를 생성하고 반환합니다.
5. **핫 리로드**: `InitalizeComponentFactory`가 다시 호출되면, 기존 DLL을 `FreeLibrary`로 해제하고 새로운 버전의 DLL을 다시 로드합니다. 이 과정에서 기존 씬에 존재하던 모든 스크립트 컴포넌트들의 상태(리플렉션 데이터)를 잠시 백업했다가, 새로운 DLL에서 생성된 컴포넌트 인스턴스에 그대로 복원하여 상태를 유지시킵니다.

`EngineCores`는 이 모든 과정에서 안정적으로 메모리에 존재하며, 실행파일과 DLL 양쪽 모두에게 일관된 모듈 접근점을 제공하는 중추적인 역할을 합니다.

### `SafeEngineCoresPtr` 래퍼 클래스

`EngineCores`의 인스턴스를 안전하게 관리하고 전역적으로 공유하기 위한 래퍼 클래스입니다.

- **`_instance`**: `std::shared_ptr<EngineCores>`
    - `EngineCores`의 실제 인스턴스를 소유하는 스마트 포인터입니다. 이를 통해 DLL 경계를 넘어도 안전하게 메모리를 관리할 수 있습니다.
- **`operator->()`**: `>` 연산자를 오버로딩하여 `SafeEngineCoresPtr` 객체를 마치 `EngineCores*` 포인터처럼 사용할 수 있게 해줍니다. 또한 내부적으로 `_instance`가 `nullptr`인지 검사하여, 코어가 생성되지 않은 상태에서 접근할 경우 `assert`를 발생시켜 문제를 조기에 발견하도록 돕습니다.

```cpp
// EngineCores.h
struct SafeEngineCoresPtr
{
    // ...
    EngineCores* operator->()
    {
        if (_instance == nullptr)
        {
            assert(L"엔진 코어가 생성되지 않았습니다.");
            __debugbreak();
        }
        return _instance.get();
    }
    // ...
private:
    std::shared_ptr<EngineCores> _instance;
};

```

# 편집 기록

## 25-08-15

- 문서 작성