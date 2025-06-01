# Notion Page
[TimeSystem (Notion)](https://toothsome-diplodocus-209.notion.site/TimeSystem-203ce05559d58060b699f9ffc93b5648?source=copy_link)

# TimeSystem

분류: EngineCore  
최종 편집 일시: 2025년 5월 31일 오전 4:42

# TimeSystem

게임 루프에서의 DeltaTime과 같은 시간 처리를 위한 시스템 클래스입니다.

윈도우의 QueryPerformanceCounter() 함수를 이용해 정밀한 델타타임 계산을 합니다.

# public

## Engine::TimeSystemUpdate()

- **접근**: `Engine` 구조체 내부 정적 함수
- **설명**: 엔진 내부에서 매 프레임 호출해야 하는 함수입니다. 내부 시간 값을 갱신합니다.

---

## Engine::TimeSystemFixedUpdate()

- **접근**: `Engine` 구조체 내부 정적 함수
- **반환**: `true`일 경우 Fixed Update를 실행해야 함
- **설명**: 고정 시간 간격 업데이트가 필요한지 여부를 판별합니다.

---

## TimeScale

- **형태**: `double`
- **구분**: public 멤버 변수
- **설명**: 시간의 흐름 속도를 제어합니다. 1.0은 정상 속도이며, 이를 조절하여 게임의 시간 흐름을 빠르게 혹은 느리게 만들 수 있습니다.

---

## FixedTimeStep

- **형태**: `double`
- **구분**: public 멤버 변수
- **설명**: Fixed Update가 호출되는 주기 시간입니다. 기본값은 0.02초로, 초당 50회 호출됩니다.

---

## MaximumDeltaTime

- **형태**: `double`
- **구분**: public 멤버 변수
- **설명**: DeltaTime의 최대값을 제한합니다. 이 값은 반드시 `FixedTimeStep` 이상이어야 하며, 기본값은 0.333333입니다.

---

## DeltaTime()

- **반환형**: `float`
- **구분**: Getter Only
- **설명**: TimeScale이 적용된 프레임 간의 시간입니다. 단위는 초입니다.

---

## UnscaledDeltaTime()

- **반환형**: `float`
- **구분**: Getter Only
- **설명**: TimeScale 영향을 받지 않는 실제 경과 시간입니다. 단위는 초입니다.

---

## FixedDeltaTime()

- **반환형**: `float`
- **구분**: Getter Only
- **설명**: FixedUpdate 루프에서 사용되는 고정된 시간 간격입니다.

---

## FixedUnscaledDeltaTime()

- **반환형**: `float`
- **구분**: Getter Only
- **설명**: TimeScale 영향을 받지 않는 고정된 시간 간격입니다.

---

## FrameCount()

- **반환형**: `unsigned long long`
- **구분**: Getter Only
- **설명**: 게임이 시작된 이후 누적된 총 프레임 수입니다.

---

## RealtimeSinceStartup()

- **반환형**: `float`
- **구분**: Getter Only
- **설명**: 프로그램 시작 이후 실제로 경과한 시간(초)을 반환합니다.

---

## RealtimeSinceStartupAsDouble()

- **반환형**: `double`
- **구분**: Getter Only
- **설명**: 프로그램 시작 이후 실제로 경과한 시간(초)을 보다 정밀한 double 단위로 반환합니다.

---

## Time()

- **반환형**: `float`
- **구분**: Getter Only
- **설명**: TimeScale이 적용된 프로그램 시작 이후의 누적 시간입니다.

---

## TimeAsDouble()

- **반환형**: `double`
- **구분**: Getter Only
- **설명**: TimeScale이 적용된 프로그램 시작 이후의 누적 시간을 double 정밀도로 반환합니다.