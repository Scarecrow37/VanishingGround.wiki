# Notion Page
[TimeSystem (Notion)](https://toothsome-diplodocus-209.notion.site/TimeSystem-203ce05559d58060b699f9ffc93b5648?source=copy_link)

# TimeSystem

분류: EngineCore  
최종 편집 일시: 2025년 8월 12일 오후 12:13

# 1. 개요

`ETimeSystem`은 게임 엔진의 모든 시간 관련 로직을 처리하는 핵심 시스템입니다. 프레임 속도에 관계없이 일관된 게임 환경을 제공하기 위해 다음과 같은 기능을 담당합니다.

- **시간 측정**: `QueryPerformanceCounter`를 이용한 고정밀 시간 측정을 기반으로, 프레임 간의 시간 간격(`DeltaTime`)과 게임 시작 후 누적된 시간을 계산합니다.
- **프레임 관리**: 가변적인 `Update`와 고정된 주기의 `FixedUpdate`를 모두 지원하여, 로직 업데이트와 물리 계산을 분리할 수 있도록 합니다.
- **시간 제어**: `TimeScale`을 통해 게임의 시간을 느리게 하거나 빠르게 하는 효과를 쉽게 구현할 수 있습니다.
- **지연 호출**: `Invoke` 함수를 통해 특정 시간 후에 원하는 함수를 안전하게 호출하는 기능을 제공합니다.

# 2. 아키텍처 및 주요 개념

## 고정밀 타이머

`ETimeSystem`은 Windows의 고정밀 타이머 API인 `QueryPerformanceCounter`와 `QueryPerformanceFrequency`를 사용하여 시간을 측정합니다. 이를 통해 마이크로초 단위의 정밀한 시간 간격을 얻을 수 있어, 부드럽고 일관된 시간 계산이 가능합니다.

## DeltaTime과 TimeScale

- **`DeltaTime`**: 이전 프레임과 현재 프레임 사이의 경과 시간(초 단위)입니다. 모든 움직임이나 시간에 따라 변하는 로직에 `DeltaTime`을 곱해주면, 컴퓨터의 성능(프레임 속도)에 관계없이 항상 일정한 속도로 동작하게 됩니다.
- **`TimeScale`**: `DeltaTime`에 곱해지는 배율 값입니다. 기본값은 `1.0`이며, 이 값을 `0.5`로 줄이면 게임이 절반 속도로 느려지고, `2.0`으로 늘리면 2배속으로 빨라집니다. 슬로우 모션과 같은 연출에 사용됩니다. `UnscaledDeltaTime`을 통해 `TimeScale`의 영향을 받지 않는 순수한 프레임 시간을 얻을 수도 있습니다.

## 고정 시간 주기 (Fixed Time Step)

물리 계산과 같이 일정한 시간 간격으로 실행되어야 하는 로직을 위해 `FixedUpdate` 개념을 지원합니다.

- `FixedTimeStep` (기본값 0.02초)마다 `TimeSystemFixedUpdate()`가 `true`를 반환합니다.
- 게임 루프는 이 반환 값을 확인하여 `FixedUpdate` 관련 로직을 호출합니다.
- 프레임 속도가 낮아 `DeltaTime`이 길어지면, 한 프레임에 `FixedUpdate`가 여러 번 호출될 수 있어 물리 시뮬레이션의 일관성을 유지합니다.

## 지연 함수 호출 (Invoke)

`Invoke` 함수는 'N초 후에 특정 함수를 실행'하는 기능을 제공합니다.

- **`Invoke(ITimeInvoker* object, ...)`**: `ITimeInvoker`를 상속받는 객체(주로 `Component`나 `GameObject`)의 `weak_ptr`을 함께 등록하여, 함수가 호출되기 전에 객체가 파괴되었는지 안전하게 확인합니다.
- **`Invoke(float delay, ...)`**: 유효성 검사 없이 함수만 등록합니다. 전역 함수나 댕글링 포인터 위험이 없는 경우에 사용됩니다.

# 3. 주요 API 및 사용법

## 정적(Static) 함수 (Engine 네임스페이스)

- **`void TimeSystemUpdate()`**: 매 프레임 호출되어야 하는 메인 업데이트 함수입니다. `DeltaTime` 등 모든 시간 값을 갱신합니다.
- **`bool TimeSystemFixedUpdate()`**: `FixedUpdate`를 실행할 시간인지 확인합니다. `true`를 반환하면 `FixedUpdate` 로직을 실행해야 합니다.
- **`void CleanUpInvokeFuntions()`**: `Invoke`로 등록된 모든 지연 함수 호출 대기열을 비웁니다. (주로 씬 전환 시 사용)

## 멤버 함수 및 프로퍼티

### 시간 제어 프로퍼티

- **`double TimeScale`**: 시간 흐름의 배율을 제어합니다. (기본값: 1.0)
- **`double FixedTimeStep`**: `FixedUpdate`가 호출되는 시간 간격(초)을 제어합니다. (기본값: 0.02)
- **`double MaximumDeltaTime`**: `DeltaTime`이 가질 수 있는 최댓값입니다. 프레임이 급격히 떨어졌을 때 오브젝트가 순간이동하는 현상을 방지합니다. (기본값: 0.333)

### 시간 정보 조회

- **`float DeltaTime() const`**: `TimeScale`이 적용된 프레임 간 경과 시간입니다.
- **`float UnscaledDeltaTime() const`**: `TimeScale`이 적용되지 않은 순수한 프레임 간 경과 시간입니다.
- **`float FixedDeltaTime() const`**: `FixedUpdate`의 실제 경과 시간입니다.
- **`float Time() const`**: 게임 시작 후 `TimeScale`의 영향을 받아 계산된 총 경과 시간입니다.
- **`float RealtimeSinceStartup() const`**: 게임 시작 후 `TimeScale`의 영향 없이 순수하게 흐른 실제 총 경과 시간입니다.
- **`unsigned long long FrameCount() const`**: 게임 시작 후 누적된 총 프레임 수입니다.

### 지연 호출

- **`void Invoke(ITimeInvoker* object, float delay, const std::function<void()>& func)`**: `object`의 유효성을 검사하는 안전한 지연 호출을 등록합니다.
- **`void Invoke(float delay, const std::function<void()>& func)`**: 유효성 검사 없는 지연 호출을 등록합니다.

## 사용 예시

```cpp
// PlayerController.cpp의 Update 함수
void PlayerController::Update()
{
    // 1. DeltaTime을 이용한 프레임 독립적인 이동
    float moveSpeed = 5.0f;
    Vector3 currentPos = transform.GetLocalPosition();
    currentPos.x += moveSpeed * UmTime.DeltaTime(); // UmTime 매크로로 전역 접근
    transform.SetLocalPosition(currentPos);

    // 2. 3초 뒤에 폭발 효과 실행 (안전한 방식)
    if (IsDead())
    {
        // this는 ITimeInvoker를 상속받는 Component
        UmTime.Invoke(this, 3.0f, [this]() {
            this->Explode();
        });
    }
}

```

# 4. 내부 구현 상세

## 시간 갱신 (`TimeSystemUpdate`)

`QueryPerformanceCounter`를 이용해 현재 시간과 이전 프레임의 시간을 비교하여 시간 차이(`tickTime`)를 계산하고, 이를 기반으로 각종 시간 변수들을 업데이트합니다.

```cpp
void ETimeSystem::TimeSystemUpdate()
{
    // 1. 프레임 카운트 증가
    ++_frameCount;

    // 2. 현재 시간과 이전 시간의 차이를 고정밀 카운터로 측정
    _previousTime = _currentTime;
    QueryPerformanceCounter(&_currentTime);
    LONGLONG tickTime = _currentTime.QuadPart - _previousTime.QuadPart;

    // 3. 누적 시간 업데이트
    _realtimeSinceStartup += tickTime; // 실제 누적 시간
    _time += tickTime * (LONGLONG)TimeScale; // TimeScale이 적용된 누적 시간

    // 4. DeltaTime 계산 (카운터 값을 초 단위로 변환)
    _unscaledDeltaTime = double(tickTime) / double(_frequency.QuadPart);
    _deltaTime = (std::min)(_unscaledDeltaTime * TimeScale, MaximumDeltaTime);

    // 5. FixedUpdate용 경과 시간 누적
    if (FixedTimeStep > std::numeric_limits<double>::epsilon())
    {
        _elapsedFixedTime += _deltaTime;
    }

    // 6. 등록된 Invoke 함수들 업데이트
    UpdateInvokeFunctions();
}
```

# 편집 기록

## 25-08-12

- 문서 가독성 개선
- 편집 기록 추가