# Notion Page
[FactoryRegister(Notion)](https://toothsome-diplodocus-209.notion.site/FactoryRegister-24ece05559d580b1aa6aed0c8f460bb4)

# FactoryRegister

분류: EngineCore  
최종 편집 일시: 2025년 8월 13일 오후 4:49

# 1. 개요

`FactoryRegister.h`는 클래스를 **팩토리(Factory)**에 자동으로 등록하여, 런타임에 문자열 키(일반적으로 클래스 이름)를 기반으로 객체를 생성할 수 있도록 지원하는 시스템입니다.

`REGISTER_CLASS` 매크로를 사용하여 특정 클래스의 생성자 정보를 팩토리에 등록하면, 프로그램의 다른 부분에서는 해당 클래스의 헤더를 직접 포함하지 않고도 객체를 생성할 수 있습니다. 이는 클래스 간의 의존성을 낮추고, 데이터 기반(Data-Driven)으로 객체를 동적으로 생성해야 할 때 매우 유용합니다.

![Register](https://github.com/user-attachments/assets/6c17cc03-d1ad-486b-af8c-9bde89c0216b)

# 2. 원리

이 시스템은 C++의 **정적 객체 초기화 순서(Static Initialization Order)**를 핵심 원리로 사용합니다.

1. **`REGISTER_CLASS` 매크로 사용**: 개발자가 특정 클래스의 `.cpp` 파일에 `REGISTER_CLASS(팩토리, 클래스)` 매크로를 사용합니다.
2. **정적 변수 생성**: 이 매크로는 `static bool` 타입의 전역 변수를 선언하고, 이 변수는 람다 함수를 통해 초기화됩니다.
3. **함수 등록**: C++ 프로그램이 시작될 때, 모든 전역 변수는 `main` 함수보다 먼저 초기화됩니다. 이때 `EFactoryRegister::AddRegisterFunc` 함수가 호출되어, "클래스 생성자를 팩토리에 등록하는 함수"가 중앙 레지스트리(`_staticRegisterFuntions`)에 저장됩니다.
4. **엔진 초기화 시 실행**: 엔진의 코어 시스템(`UmCores`)이 초기화된 후, `EFactoryRegister::InvokeRegister()`가 호출됩니다.
5. **팩토리 등록 완료**: `InvokeRegister`는 저장해 두었던 모든 등록 함수들을 순차적으로 실행하고, 이 과정에서 각 클래스의 생성자 정보가 `FactoryConstructor`를 상속받은 특정 팩토리 클래스의 `_staticConstructorMap`에 최종적으로 등록됩니다.

이러한 지연 등록 방식은 DLL 환경에서 발생할 수 있는 문제를 포함하여, 정적 초기화 순서가 꼬이는 문제를 방지하고 안정적으로 팩토리 시스템이 동작하도록 보장합니다.

# 3. 주요 특징

- **자동 등록**: `REGISTER_CLASS` 매크로를 `.cpp` 파일에 한 줄 추가하는 것만으로 클래스가 해당 팩토리에 자동으로 등록됩니다.
- **타입 안전성**: `FactoryConstructor` 템플릿 클래스를 통해, 각 팩토리는 자신이 생성해야 할 객체들의 공통 기반 타입을 명확히 알고 있습니다.
- **문자열 기반 생성**: `typeid(클래스).name()`을 통해 얻은 고유한 문자열 키를 사용하여 객체를 생성하므로, 데이터 파일(JSON, XML 등)에 클래스 이름을 저장해두고 동적으로 객체를 생성하는 데 적합합니다.
- **의존성 감소**: 객체를 생성하는 쪽에서 구체적인 클래스 타입을 알 필요가 없으므로, 시스템 간의 결합도를 낮추고 유연성을 높입니다.

# 4. 주요 API 및 사용법

## 주요 구성 요소

- **`FactoryConstructor<T>` (클래스 템플릿)**
    - 팩토리 역할을 하는 클래스가 상속받아야 하는 기반 클래스입니다.
    - `T`에는 팩토리가 생성할 객체들의 공통 기반 타입을 명시합니다. (예: `Component`, `Weapon`)
    - `RegisterConstructor`, `NewInstance`, `NewInstanceWithKey` 등 정적 멤버 함수를 제공합니다.
- **`EFactoryRegister` (클래스)**
    - 모든 클래스 팩토리 등록 함수를 임시로 수집하고, 엔진 초기화 시점에 일괄적으로 실행하는 중앙 관리자입니다.
- **`REGISTER_CLASS(FACTORY, CLASS)` (매크로)**
    - 클래스를 팩토리에 등록하는 핵심 매크로입니다. **반드시 `.cpp` 파일에서 사용해야 합니다.**
    - `FACTORY`: 등록할 대상 팩토리 클래스 이름 (예: `ComponentFactory`)
    - `CLASS`: 등록될 클래스 이름 (예: `PlayerController`)

## 사용 예시

`TurnAction`이라는 기본 클래스를 상속받는 `AdditionalDamageAction` 클래스를 만들고, 이를 `TurnActionFactory`에 등록하여 사용하는 실제 예시입니다.

**1. 팩토리 및 기반 클래스 정의**

```cpp
// TurnAction.h
#pragma once
#include "TurnActionEnums.h" // TurnActionType enum 정의

class TurnAction
{
public:
    TurnAction(TurnActionType _type);
    virtual ~TurnAction();

    virtual void Init() = 0;
    virtual void Update() = 0;
    virtual void Release() = 0;

    TurnActionType GetType() { return m_Type; }

protected:
    TurnActionType m_Type;
};

// TurnActionFactory.h
#pragma once
#include "Engine/EngineCore/FactoryRegister.h"
#include "TurnAction.h"

// TurnAction* 타입을 생성하는 팩토리
class TurnActionFactory : public FactoryConstructor<TurnAction>
{
};

// TurnActionType enum (TurnActionEnums.h)
enum class TurnActionType
{
    None = 0,
    Attack,
    Move,
    Recovery,
    Condition,
    AdditionalDamage, // AdditionalDamageAction에 해당하는 타입
    Token,
    WeaponStas,
    Max,
};

```

**2. 구체적인 클래스 구현 및 등록**

`AdditionalDamageAction` 클래스는 `TurnAction`을 상속받고, `.cpp` 파일에서 `REGISTER_TURN_ACTION` 매크로를 통해 `TurnActionFactory`에 자동으로 등록됩니다.

```cpp
// AdditionalDamageAction.h
#pragma once
#include <TurnSystem/TurnAction/TurnAction.h> // TurnAction 상속

class AdditionalDamageAction : public TurnAction
{
public:
    AdditionalDamageAction();
    ~AdditionalDamageAction() override;

    // TurnAction의 순수 가상 함수 구현
    void Init() override;
    void Update() override;
    void Release() override;

    // 기타 멤버 함수 및 프로퍼티 (FactoryRegister와 직접 관련 없는 부분은 생략)
};

// AdditionalDamageAction.cpp
#pragma once
#include "pchScripts.h"
#include "AdditionalDamageAction.h"
#include <TurnSystem/TurnAction/TurnActionFactory.h> // 팩토리 헤더 포함

// AdditionalDamageAction 클래스를 TurnActionFactory에 등록
// 이 매크로는 내부적으로 REGISTER_CLASS(TurnActionFactory, AdditionalDamageAction)와 유사하게 동작합니다.
REGISTER_TURN_ACTION(AdditionalDamageAction)

AdditionalDamageAction::AdditionalDamageAction()
    : TurnAction(TurnActionType::AdditionalDamage) // 생성자에서 타입 지정
{
}

AdditionalDamageAction::~AdditionalDamageAction()
{
}

void AdditionalDamageAction::Init() {}
void AdditionalDamageAction::Update() {}
void AdditionalDamageAction::Release() {}

```

**3. 팩토리를 통한 객체 생성**

등록된 `AdditionalDamageAction` 객체를 `TurnActionFactory`를 통해 생성하고 사용하는 예시입니다.

```cpp
// 다른 로직 파일 (예: GameFlowManager.cpp)
#include "TurnActionFactory.h"
#include "AdditionalDamageAction.h" // typeid를 사용하기 위해 헤더 포함

void CreateAndExecuteTurnAction()
{
    // 1. 엔진 초기화 시 EFactoryRegister::InvokeRegister()가 호출되었다고 가정

    // 2. 타입 ID를 통해 객체 생성 (가장 일반적인 방법)
    TurnAction* action1 = TurnActionFactory::NewInstance<AdditionalDamageAction>();
    if (action1)
    {
        action1->Init();
        action1->Update();
        // ... 사용 후
        delete action1;
    }

    // 3. 문자열 키를 통해 객체 생성 (데이터 기반 로딩 시 유용)
    // typeid(AdditionalDamageAction).name()은 컴파일러마다 다를 수 있으므로,
    // 실제 사용 시에는 문자열 리터럴을 직접 사용하거나, 별도의 매핑 시스템을 고려해야 합니다.
    const char* actionKey = typeid(AdditionalDamageAction).name();
    TurnAction* action2 = TurnActionFactory::NewInstanceWithKey(actionKey);
    if (action2)
    {
        action2->Init();
        action2->Update();
        // ... 사용 후
        delete action2;
    }
}

```

# 수정 내역

## 25-08-13

- `FactoryRegister.h` 분석 문서 초안 작성