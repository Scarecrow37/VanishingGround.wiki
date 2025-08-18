# Notion Page
[InputReceiver(Notion)](https://toothsome-diplodocus-209.notion.site/InputReceiver-253ce05559d58058b9fff7e5ee96e6f3?source=copy_link)

# InputReceiver

분류: GameCore  
최종 편집 일시: 2025년 8월 18일 오후 7:20

# InputReceiver

## 개요

`InputReceiver`는 사용자 입력을 처리해야 하는 컴포넌트가 상속받아 사용하는 기반 클래스입니다. 특정 입력 이벤트가 발생했을 때 지정된 멤버 함수(콜백)가 호출되도록 바인딩하는 기능을 제공합니다.

또한, `InputReceiver`를 상속받은 컴포넌트가 소멸될 때, 바인딩된 모든 입력 이벤트를 **효율적으로 자동 해제**하여 메모리 누수나 댕글링 포인터와 같은 문제를 방지합니다.

## 필요 이유

- **이벤트 기반 프로그래밍**: `Update` 함수에서 매 프레임마다 `if (Input.GetKeyDown(...))`과 같이 입력을 확인하는 방식은 코드를 복잡하게 만들고 비효율적입니다. `InputReceiver`는 특정 입력이 발생했을 때만 코드가 실행되도록 하는 이벤트 기반(Event-Driven) 방식을 제공하여 코드를 더 깔끔하고 효율적으로 만듭니다.
- **안전하고 효율적인 리소스 관리**: 컴포넌트가 파괴될 때 입력 시스템에 등록된 콜백 함수를 자동으로 제거해 줍니다. 특히, **소멸 시점에는 공유된 플래그만 변경하는 O(1)의 매우 빠른 처리를 수행**하고, 실제 메모리 해제는 `InputSystem`이 일괄적으로 처리하여 성능 저하를 최소화합니다.
- **관심사 분리**: 입력 처리 로직을 실제 동작 코드와 분리할 수 있습니다. `BindInputAction`을 통해 "W키가 눌리면 MoveForward 함수를 실행하라"고 선언적으로 명시할 수 있어 코드의 가독성과 유지보수성이 향상됩니다.

## 사용법

`InputReceiver`를 사용하려면, 입력을 받고자 하는 컴포넌트가 `public InputReceiver`를 상속받아야 합니다.

### 입력 처리 시점 및 설계 가이드

**매우 중요:** 엔진의 모든 입력 콜백은 `FixedUpdate`나 `Update`와 같은 게임 로직 라이프사이클보다 **먼저** 호출됩니다.

이는 입력 감지와 로직 처리를 명확히 분리하여 실행 순서로 인한 버그를 원천적으로 방지하기 위함입니다. 따라서 아래와 같은 설계 규칙을 반드시 따라야 합니다.

1. **입력 콜백 함수**: `BindInputAction`에 등록된 함수 내에서는 실제 로직(이동, 공격, 물리 연산 등)을 처리하지 않습니다. 대신, 상태를 기록하는 **플래그나 값만 변경**합니다.
2. **게임 로직 함수**: `FixedUpdate` (물리 기반 로직)나 `Update` (물리 외 로직)에서 앞서 변경된 플래그나 값을 확인하고, 실제 로직을 처리합니다.

이 방식을 통해 모든 게임 로직이 정해진 라이프사이클 안에서 예측 가능하게 동작하도록 보장할 수 있습니다.

### 사용 예시

```cpp
// PlayerController.h
#pragma once
#include "Component.h"
#include "InputReceiver.h"

class PlayerController : public Component, public InputReceiver
{
public:
    PlayerController(GameObject* gameObject);
    virtual void Start() override;
    virtual void FixedUpdate() override;

private:
    // 입력 콜백 함수
    void OnMoveInput(const Input::Controller& controller);
    void OnStopInput(const Input::Controller& controller);

    // 입력 상태를 저장할 변수
    Vector3 _moveDirection = Vector3::Zero;
};

// PlayerController.cpp
#include "PlayerController.h"

PlayerController::PlayerController(GameObject* gameObject)
    : Component(gameObject)
{
}

void PlayerController::Start()
{
    // W 키가 눌리고 있을 때(PRESS) OnMoveInput 함수를 호출
    BindInputAction(ControllerButton::KEY_W, Action::PRESS, this, &PlayerController::OnMoveInput);
    // W 키에서 손을 뗐을 때(UP) OnStopInput 함수를 호출
    BindInputAction(ControllerButton::KEY_W, Action::UP, this, &PlayerController::OnStopInput);
}

// [1. 입력 처리] - 콜백에서는 값만 변경
void PlayerController::OnMoveInput(const Input::Controller& controller)
{
    // 실제 이동 로직을 처리하지 않고, 방향 값만 설정
    _moveDirection = Vector3::Forward;
}

void PlayerController::OnStopInput(const Input::Controller& controller)
{
    // 이동 방향을 초기화
    _moveDirection = Vector3::Zero;
}

// [2. 로직 처리] - FixedUpdate에서 변경된 값을 사용
void PlayerController::FixedUpdate()
{
    // _moveDirection 값을 기반으로 실제 캐릭터를 이동시킴
    if (_moveDirection != Vector3::Zero)
    {
        // rigidbody->AddForce(_moveDirection * _speed);
        // transform->Translate(_moveDirection * _speed * Time.GetDeltaTime());
    }
}

```

## 내부 구현

### 바인딩 과정

1. `BindInputAction`이 호출되면, `InputSystem`의 `RegisterInputReceiver` 함수가 실행됩니다.
2. `InputReceiver` 객체가 **처음으로 입력을 바인딩**하는 경우(`_isDestroy`가 `nullptr`인 경우), `std::make_shared<bool>(false)`를 통해 '파괴 여부 플래그'를 동적 할당하고 `std::shared_ptr`로 만듭니다. 이 `shared_ptr`는 `InputSystem`의 콜백 리스트와 `InputReceiver`의 `_isDestroy` 멤버에 각각 저장됩니다.
3. 만약 해당 `InputReceiver` 객체가 **이미 다른 입력을 바인딩한 적이 있다면**(`_isDestroy`가 유효한 포인터라면), 새로운 플래그를 만들지 않습니다. 대신 **기존에 생성된 `shared_ptr`를 재사용**하여 새로운 콜백과 함께 `InputSystem`의 리스트에 추가합니다.
4. 이러한 최적화를 통해, 하나의 `InputReceiver` 객체에 속한 모든 입력 콜백들은 **단 하나의 '파괴 여부 플래그'를 공유**하게 됩니다.

### 언바이딩 (해제) 과정

1. `InputReceiver` 객체가 소멸되면, 소멸자는 자신이 가진 `_isDestroy` (`shared_ptr`)를 통해 힙에 있는 '파괴 여부 플래그'의 값을 `true`로 변경합니다.
2. 이 과정은 리스트 검색 없이 포인터 역참조 한 번으로 끝나므로 **O(1)의 매우 빠른 속도**를 보장합니다.

### 콜백 정리

1. 매 프레임 `InputSystem`의 업데이트 함수(`UpdateInput`)는 전체 콜백 리스트를 순회합니다.
2. 순회 중, `shared_ptr`가 가리키는 '파괴 여부 플래그'가 `true`인 콜백을 발견하면 리스트에서 최종적으로 제거합니다.
3. `InputReceiver` 객체는 이미 소멸되었으므로, `InputSystem`이 리스트에서 해당 `shared_ptr`들을 모두 제거하면 플래그의 참조 카운트(reference count)는 0이 됩니다.
4. **참조 카운트가 0이 되는 순간, `shared_ptr`의 스마트 포인터 메커니즘에 의해 플래그의 메모리는 자동으로 해제**됩니다. 이로써 메모리 누수 없이 안전하고 효율적인 관리가 완성됩니다.

# 편집 기록

## 25-08-18

InputReceiver 문서 작성