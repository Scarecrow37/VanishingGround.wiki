# Notion Page
[Component(Notion)](https://toothsome-diplodocus-209.notion.site/Component-1c1ce05559d580619e43e44bb878267d?pvs=4)

# Component

분류: GameCore  
최종 편집 일시: 2025년 5월 28일 오전 4:02

# Component

게임 오브젝트에 부착되어 다양한 기능을 수행하는 클래스를 만들기 위한 베이스 클래스입니다.
게임 오브젝트에 추가된 컴포넌트는 매 프레임 조건에 맞는 가상 함수들이 호출되면서 해당 기능을 수행합니다.
모든 컴포넌트의 코드는 DLL로 개별 관리되며, 에디터가 켜진 상태에서도 DLL 프로젝트를 다시 빌드하고 핫 리로드를 통해 로드할 수 있도록 설계되었습니다.

모든 파생 컴포넌트 클래스는 ComponentFactory에서 관리됩니다.
ComponentFactory는 typeid().name()의 값을 키(key)로 사용하고, 해당 컴포넌트를 생성하는 함수 포인터를 값(value)으로 저장합니다.
게임 오브젝트에 컴포넌트를 추가할 때는 반드시 ComponentFactory를 통해 생성해야 합니다.

헤더 : Engine/GameCore/Component.h

# Life cycle virtual function

하이러키에 오브젝트가 Active 상태이면서, 컴포넌트가 Enable 상태인 컴포넌트들은 다음과 같은 가상 함수들이 호출됩니다.

## void Reset()

이 함수는 ComponentFactory.AddComponentToObject() 직후 호출됩니다.

생성 이후 바로 호출됩니다.

에디터 모드, 런타임 모드 상관 없이 게임 오브젝트에 추가하는 즉시 1회 호출됩니다.

## void Awake()

이 함수는 항상 Start 함수 전에 호출되며 프리팹이 인스턴스화 된 직후에 호출됩니다.

게임 오브젝트의 Active가 false 상태인 경우 Awake 함수는 true가 될때까지 호출되지 않습니다.

Awake는 반드시 Start 보다 먼저 호출되는것을 보장받습니다.

## void OnEnable()

오브젝트가 활성화된 경우에만 호출됩니다.

컴포넌트의 Enable 활성화 직후 이 함수를 호출합니다 false 상태인 경우 true가 될때까지 호출되지 않습니다.

## void OnDisable()

오브젝트가 활성화된 경우에만 호출됩니다.

컴포넌트의 Disable 활성화 이후 이 함수를 호출합니다 true 상태인 경우 false가 될때까지 호출되지 않습니다.

## void Start()

컴포넌트의 첫번째 Update 전에 한번 호출됩니다.

Start 함수는 씬 시작시 다른 모든 컴포넌트들의 Awake 호출 이후 순차적으로 호출됩니다.

씬 실행 도중 생성되는 오브젝트들은 Awake가 먼저 호출되는것을 보장 할 수 없습니다.

## void FixedUpdate()

FixedUpdate 는 종종 Update 보다 더 자주 호출됩니다.

프레임 속도가 낮은 경우 프레임당 여러 번 호출될 수 있으며 프레임 속도가 높은 경우 프레임 사이에 호출되지 않을 수 있습니다.

## void Update()

Update 는 프레임당 한 번 호출됩니다. 

## void LateUpdate()

LateUpdate 는 Update가 모두 끝난 후 호출됩니다.

## void OnDestroy()

OnDestroy 는 모든 라이프 사이클 순회 이후 파괴 예정된 컴포넌트들이 파괴되기 직전에 호출됩니다.

## void OnApplicationQuit()

OnApplicationQuit 은 Application::Quit이 호출되면 호출됩니다.

# public

## std::weak_ptr<Component> GetWeakPtr()

이 컴포넌트의 weak_ptr을 반환합니다. 

컴포넌트의 약한 참조를 하거나, 생명주기를 확인하기 위한 함수입니다.

## PROPERTY GETTER ONLY gameObject

이 컴포넌트가 부착된 GameObject를 반환합니다.

## PROPERTY  GETTER ONLY transform

이 컴포넌트가 부착된 오브젝트의 transform을 반환합니다.

## PROPERTY Enable

컴포넌트의 Enable 여부 입니다.

## const char* ClassName()

이 컴포넌트의 클래스 이름입니다.

MVSC 기준 typeid().name()에서 class를 뺀 값과 같습니다.

## Component::Type GetType()

이 컴포넌트의 타입을 반환합니다.

Component::Type은 enum class로 특수한 컴포넌트들의 타입을 위해 존재합니다.

- GENERIC 일반적인 컴포넌트입니다.
- RENDER 렌더링을 필요하는 컴포넌트입니다.

## int GetIndex()

이 컴포넌트가 추가된 오브젝트에서의 인덱스를 반환합니다.

## template <ComponentType T> TComponent& AddComponent()

템플릿 파라미터로 받는 컴포넌트를 추가합니다.

typeid().name()을 키값으로 Component 팩토리에 컴포넌트 추가를 요청합니다.

컴포넌트를 상속받은 클래스만 추가 가능합니다.

## template <ComponentType T> TComponent* GetComponent()

템플릿 파라미터에 해당하는 컴포넌트를 반환합니다.

존재하지 않는 컴포넌트면 nullptr을 반환합니다.

## template <ComponentType T> TComponent* GetComponentAtIndex(size_t index)

해당 인덱스에 해당하는 컴포넌트를 템플릿 파라미터로 안전 캐스팅해 반환합니다.

실패시 nullptr을 반환합니다.

## template <ComponentType T> std::vector<TComponent*> GetComponents()

템플릿 파라미터에 해당하는 컴포넌트를 전부 찾아 vector로 반환합니다.

## size_t GetComponentCount()

이 오브젝트에 부착된 컴포넌트 개수를 반환합니다.

# 컴포넌트 DLL

컨텐츠 코드의 생산성을 위해 모든 컴포넌트 코드는 DLL 프로젝트에서 빌드됩니다.

DLL 로드 및 컴포넌트 생성 관리는 ComponentFactory 클래스에서 맡고 있으며, 

스크립트와 DLL 모두 같은 엔진 정적 라이브러리를 참조합니다.

따라서 다음과 같은 제약이 있습니다.

## 1. shared_ptr의 dll heap 참조 문제

컴포넌트에서 생성한 std::shared_ptr 객체를 exe 메모리 영역에서 참조하면 안됩니다.

DLL 힙 메모리 레이아웃이 DLL이 언로드될때 파괴되기 때문에 exe에서 참조하고 있던 dll heap이 손상되어 프로그램이 중단됩니다.

## 2. 전역 변수 메모리 영역 분리 문제

dll에서도 사용하는 엔진 시스템은 UmCore를 통해 접근해야합니다.

dll에서는 초기화 함수로 공유받는 EngineCores 객체를 공유해서 접근해야 하기 때문에 exe의 전역변수 메모리에 접근 불가능합니다.