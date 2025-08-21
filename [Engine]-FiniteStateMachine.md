# Notion Page
[FiniteStateMachine (Notion)](https://toothsome-diplodocus-209.notion.site/FiniteStateMachine-256ce05559d5806fa312ffa202ddea0a?source=copy_link)

# FiniteStateMachine

분류: GameCore  
최종 편집 일시: 2025년 8월 21일 오후 11:16

# 개요

FSM 시스템은 다음과 같은 주요 클래스로 구성됩니다.

- `FiniteStateMachine`: FSM의 핵심 로직을 담당하는 메인 컴포넌트입니다.
- `FSMState`: 특정 상태(예: 대기, 이동, 공격)의 동작을 정의하는 클래스입니다.
- `FSMCondition`: 한 상태에서 다른 상태로 전이(Transition)하기 위한 조건을 정의하는 클래스입니다.

# 필요 이유

캐릭터와 같이 복잡한 동작을 가지는 오브젝트는 다양한 상태를 가집니다. 예를 들어, 플레이어 캐릭터는 '가만히 서 있는 상태', '움직이는 상태', '점프하는 상태', '공격하는 상태' 등을 가질 수 있습니다.

이러한 상태들을 `if/else`나 `switch` 문으로만 관리하면 코드가 복잡해지고, 새로운 상태를 추가하거나 기존 상태를 수정하기 어려워집니다. FSM을 사용하면 각 상태의 로직과 상태 간의 전환 규칙을 명확하게 분리하여 코드의 가독성과 유지보수성을 크게 향상시킬 수 있습니다.

# 사용법

FSM을 사용하는 과정은 크게 **State/Condition 정의**, **FSM 컴포넌트에 등록 및 설정**의 단계로 나뉩니다.

## 1. State 클래스 정의

먼저, FSM에서 사용할 각 상태를 `FSMState`를 상속받아 구현합니다.

- `OnEnter()`: 상태에 처음 진입했을 때 1회 호출됩니다.
- `OnUpdate()`: 해당 상태가 유지되는 동안 매 프레임 호출됩니다.
- `OnExit()`: 다른 상태로 전환되어 현재 상태를 빠져나갈 때 1회 호출됩니다.

**중요:** 새로 만든 State 클래스는 `REGISTER_CLASS` 매크로를 사용하여 팩토리에 반드시 등록해야 합니다.

```cpp
// PlayerIdleState.h
#pragma once
#include "GameCore/FSM/FSMState.h"

class PlayerIdleState : public FSMState
{
public:
    void OnEnter() override;
    void OnUpdate() override;
    void OnExit() override;
};

// PlayerIdleState.cpp
#include "pchScripts.h"
#include "PlayerIdleState.h"
#include "GameCore/FSM/Factory/FSMStateFactory.h"

// FSMStateFactory에 해당 클래스를 등록합니다.
REGISTER_CLASS(FSMStateFactory, PlayerIdleState);

void PlayerIdleState::OnEnter() { /* 예: Idle 애니메이션 재생 */ }
void PlayerIdleState::OnUpdate() { /* 매 프레임 실행할 로직 */ }
void PlayerIdleState::OnExit() { /* 다른 상태로 전환될 때 처리할 내용 */ }

```

## 2. Condition 클래스 정의

다음으로, 상태 전이가 발생할 조건을 `FSMCondition`을 상속받아 구현합니다.

- `Evaluate()`: 매 프레임 호출되며, `true`를 반환하면 조건이 충족된 것으로 간주하여 상태 전이가 일어납니다.

**중요:** 새로 만든 Condition 클래스도 `REGISTER_CLASS` 매크로를 사용하여 팩토리에 반드시 등록해야 합니다.

```cpp
// ShouldMoveCondition.h
#pragma once
#include "GameCore/FSM/FSMCondition.h"

class ShouldMoveCondition : public FSMCondition
{
public:
    bool Evaluate() override;
};

// ShouldMoveCondition.cpp
#include "pchScripts.h"
#include "ShouldMoveCondition.h"
#include "GameCore/FSM/Factory/FSMConditionFactory.h"

REGISTER_CLASS(FSMConditionFactory, ShouldMoveCondition);

bool ShouldMoveCondition::Evaluate()
{
    // 예: MoveSpeed가 0이 아니면 전이
    MovementComponent* movementComponent = GetFSM().GetComponent<MovementComponent>();
    if(nullptr != movementComponent)
    {
        return 0.f != movementComponent->MoveSpeed;
    }
    return false;
}

```

## 3. FSM 컴포넌트 설정

FSM을 사용할 게임 오브젝트에 `FiniteStateMachine` 컴포넌트를 추가하고, 위에서 정의한 State와 Condition들을 등록 및 설정합니다. 이 과정은 보통 FSM을 제어할 스크립트의 `Awake()`나 `Start()` 함수에서 수행합니다.

```cpp
// PlayerController.cpp
void PlayerController::Awake()
{
    FiniteStateMachine* fsm = AddComponent<FiniteStateMachine>();

    // 1. FSM에서 사용할 State와 Condition 객체들을 추가합니다.
    fsm->AddState<PlayerIdleState>();
    fsm->AddState<PlayerMoveState>();
    fsm->AddCondition<ShouldMoveCondition>();
    fsm->AddCondition<ShouldIdleCondition>();

    // 2. 전이(Transition) 규칙을 설정합니다.
    // PlayerIdleState에서 ShouldMoveCondition이 충족되면 PlayerMoveState로 전이
    fsm->AddTransition<PlayerIdleState, ShouldMoveCondition, PlayerMoveState>();

    // PlayerMoveState에서 ShouldIdleCondition이 충족되면 PlayerIdleState로 전이
    fsm->AddTransition<PlayerMoveState, ShouldIdleCondition, PlayerIdleState>();

    // 3. FSM의 시작 상태를 설정합니다.
    fsm->SetEntryState<PlayerIdleState>();
}

```

## 4. Any State(모든 상태)에서의 전이 설정

때로는 현재 상태가 무엇이든 상관없이 특정 조건이 만족되면 항상 특정 상태로 전환되어야 하는 경우가 있습니다. (예: 피격, 사망 상태)

이때는 `AddTransition`의 템플릿 인자에서 첫 번째 `StateType`을 생략하여 설정할 수 있습니다.

```cpp
// PlayerController.cpp
void PlayerController::Awake()
{
    // ... (이전 설정) ...

    // 예시: 피격 상태 및 조건 추가
    fsm->AddState<PlayerHitState>();
    fsm->AddCondition<IsHitCondition>();

    // '어떤 상태에서든' IsHitCondition 조건이 만족되면 PlayerHitState로 전이합니다.
    fsm->AddTransition<IsHitCondition, PlayerHitState>();
}

```

# 내부 구현

- **FSM Entity 생명주기**: `FiniteStateMachine` 컴포넌트의 `Awake`, `Start`가 호출될 때, 등록된 모든 `FSMState`와 `FSMCondition` 객체들의 `OnAwake`, `OnStart` 함수를 각각 호출해줍니다. 이를 통해 각 FSM Entity는 자신만의 초기화 코드를 실행할 수 있습니다.
    
    ```cpp
    // FiniteStateMachine::OnAwakeFSMEntities()
    for (auto& [key, state] : _stateMap)
    {
        state->OnAwake(); // 각 State의 OnAwake() 호출
    }
    
    ```
    
- **팩토리 기반 생성**: `FSMState`와 `FSMCondition`은 `FSMStateFactory`와 `FSMConditionFactory`를 통해 동적으로 생성됩니다. `REGISTER_CLASS(Factory, ClassName)` 매크로는 클래스의 생성자 정보를 팩토리에 등록하는 역할을 합니다.
    
    ```cpp
    // PlayerIdleState.cpp
    REGISTER_CLASS(FSMStateFactory, PlayerIdleState);
    
    ```
    
- **전이 관리**: `FiniteStateMachine`은 등록된 `Transition` 목록을 가지고 있으며, 매 프레임 현재 상태(`_currState`)와 Any State(`nullptr`)에서 나가는 모든 전이 조건(`FSMCondition`)을 검사합니다.
    
    ```cpp
    // FiniteStateMachine::CheckTransitionCodition()
    if (true == transition.Condition->Evaluate()) // 조건 충족 여부 확인
    {
        _nextState = transition.NextState; // 다음 상태로 지정
    }
    
    ```
    
- **업데이트 루프**: FSM의 `Update()` 함수는 크게 `ChangeTransition()`과 `UpdateTransition()`으로 나뉩니다.
    1. `ChangeTransition()`: 전이 조건을 검사하여 다음 상태(`_nextState`)가 결정되면, 현재 상태의 `OnExit()`을 호출하고 다음 상태의 `OnEnter()`를 호출하여 상태를 전환합니다.
        
        ```cpp
        // FiniteStateMachine::ChangeTransition()
        _currState->OnExit();
        _currState = _nextState;
        _currState->OnEnter();
        
        ```
        
    2. `UpdateTransition()`: 상태 전환이 없으면, 현재 상태의 `OnUpdate()`를 매 프레임 호출합니다.
        
        ```cpp
        // FiniteStateMachine::UpdateTransition()
        if (nullptr != _currState)
        {
            _currState->OnUpdate();
        }
        
        ```
        
- **직렬화**: `ReflectFields` 및 관련 이벤트 함수를 통해 FSM의 상태, 조건, 전이 정보들이 씬 파일(.umap)에 저장되거나 로드될 수 있습니다. 이를 통해 에디터에서 설정한 FSM 구성을 런타임에 그대로 사용할 수 있습니다.
    
    ```cpp
    // FiniteStateMachine::SerializedReflectEvent()
    ReflectFields->StateReflectDatas[key] = state->SerializedReflectFields();
    
    ```