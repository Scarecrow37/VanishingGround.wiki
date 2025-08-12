# Notion Page
[ReflectHelper(Notion)](https://toothsome-diplodocus-209.notion.site/ReflectHelper-1d0ce05559d580169ad1dd98195d0314?pvs=4)

# ReflectHelper

분류: ClassCore  
최종 편집 일시: 2025년 8월 12일 오전 11:50

# ReflectHelper

Reflect-cpp 라이브러리를 랩핑해서, 클래스 상속관계 구조에서의 지원 및 TProperty 클래스와의 통합을 위한 헬퍼 모음 헤더입니다.

![Reflect](https://github.com/user-attachments/assets/5fa9f8d2-c6e5-451b-b45c-2945153238cb)

# 필독

이 시스템은 reflect-cpp 라이브러리를 사용하며 엔진 서드파티에 포함되어있습니다.

[https://github.com/getml/reflect-cpp](https://github.com/getml/reflect-cpp)

c++ 클래스간 상속 지원을 위해 리플랙션용 매크로는 다양한 가상함수들을 자동으로 정의 및 override 합니다.

직접 정의하거나, 사용자가 호출 가능한 함수는 Pascal Case로 정의되어있습니다.

```cpp
class ReflectTestClass : 
    public ReflectSerializer
{
public:
    ReflectTestClass() = default;
    virtual ~ReflectTestClass() override = default;

    void Func()
    { 
        std::string data = this->SerializedReflectFields(); //호출 가능. (override는 자동)
        this->DeserializedReflectFields(data);              //호출 가능. (override는 자동)
    }

protected:
    virtual void SerializedReflectEvent() override {}   //재정의 가능
    virtual void DeserializedReflectEvent() override {} //재정의 가능

protected:
    REFLECT_FIELDS_BEGIN(ReflectSerializer)
    REFLECT_FIELDS_END(ReflectTestClass)
};
```

## 중요!

매크로가 자동으로 정의하고, 호출하는 함수들은 Snake Case로 정의되어있습니다.

이 함수들을 호출하거나 사용하면 예상하지 못한 동작이 일어날 수 있습니다.

```cpp
//직접 사용하면 안되는 가상 함수들 (Snake Case)
protected:
    struct reflect_fields_struct
    {
    };
    virtual void make_reflect_fields(void*& fields, unsigned long long& size)
    {
        assert(!"REFLECT_FIELDS가 정의되지 않았습니다.");
        size_t size_of = sizeof(ReflectSerializer::reflect_fields_struct);
        fields         = malloc(size_of);
        new (fields) ReflectSerializer::reflect_fields_struct();
        size = size_of;
    }
    virtual void  serialized_reflect_event_recursive() {}
    virtual void  deserialized_reflect_event_recursive() {}
    virtual void* get_reflect_fields() final
    {
        if (_reflectFields == nullptr)
        {
            make_reflect_fields(_reflectFields, _fieldsSize);
        }
        return _reflectFields;
    }
```

# 사용법

## ReflectSerializer

리플렉션 맴버들의 자동 직렬화 및 ImGUI 에더티 자동 연동을 사용하기 위한 베이스 클래스입니다. 

리플렉션을 사용할 클래스의 최상위 클래스는 반드시 이 클래스를 상속받아야합니다.

## 선언

### #define REFLECT_FIELDS_BEGIN(BASE)

리플렉션 맴버들의 시작을 나타냅니다. 이후 정의되는 타입의 변수들은 자동 직렬화 및 리플렉션 항목에 포함됩니다.

- BASE : 이 클래스에 부모 클래스입니다.

### #define REFLECT_FIELDS_END(CLASS)

리플렉션 맴버들의 끝을 나타냅니다.

- CLASS : 이 클래스 입니다.

### #define REFLECT_PROPERTY(...)

 ImGui 에디터에서 접근 가능하도록 할 프로퍼티 맴버나 리플렉션 맴버를 선택합니다.

이후 ImGuiDrawPropertys(); 맴버 함수를 호출해서 ImGui 드로우를 요청할 수 있습니다.

## 클래스에서 사용하기

```cpp
class MyBaseClass : 
    public ReflectSerializer //반드시 최상위 클래스에서 한번 상속받아야합니다.
{
public:
    MyBaseClass() = default;
    virtual ~MyBaseClass() override = default;

public:
    REFLECT_FIELDS_BEGIN(ReflectSerializer) //리플렉션 맴버들 시작
    int myInt = 0;
    float myFloat = 0.f;
    REFLECT_FIELDS_END(MyBaseClass)         //리플렉션 맴버들 끝
};
```

이후 해당 클래스의 맴버 변수에는 ReflectFields 라는 맴버가 생성되며, → 연산자로 접근 가능합니다.

```cpp
void MyFunc()
{
    MyBaseClass base;

    base.ReflectFields->myInt = 10;
    base.ReflectFields->myFloat = 3.14f;
}
```

SerializedReflectFields(); 맴버 함수를 호출하면 해당 리플렉션 맴버들의 데이터를 json 형식으로 자동으로 직렬화해서 반환합니다.

```cpp
void MyFunc()
{
    MyBaseClass base;

    base.ReflectFields->myInt = 10;
    base.ReflectFields->myFloat = 3.14f;

    std::string serializedData = base.SerializedReflectFields();
}
```

위 코드를 실행하면 serializedData는 다음과 같은 값을 가집니다.

```json
{"myInt":10,"myFloat":3.140000104904175}
```

DeserializedReflectFields(); 맴버 함수를 호출하면, 역직렬화해서 리플렉션 맴버의 값을 대입할 수 있습니다.

```cpp
void MyFunc()
{
    MyBaseClass base;

    base.ReflectFields->myInt = 10;
    base.ReflectFields->myFloat = 3.14f;

    std::string serializedData = base.SerializedReflectFields();
    base.DeserializedReflectFields(serializedData);
}
```

### 사용 가능한 자동 직렬화 컨테이너들

사용 가능한 자동 직렬화 stl 타입들은 다음과 같습니다.

- `std::array`
- `std::deque`
- `std::filesystem::path`
- `std::forward_list`
- `std::map`
- `std::multimap`
- `std::multiset`
- `std::list`
- `std::optional`
- `std::pair`
- `std::set`
- `std::shared_ptr`
- `std::string`
- `std::tuple`
- `std::unique_ptr`
- `std::unordered_map`
- `std::unordered_multimap`
- `std::unordered_multiset`
- `std::unordered_set`
- `std::variant`
- `std::vector`

### ImGui 창에서 수정 가능하도록 하기

REFLECT_PROPERTY 매크로를 사용해 ImGui에서 편집 가능하도록 허용할 수 있습니다.

```cpp
class MyBaseClass : 
    public ReflectSerializer
{
public:
    MyBaseClass() = default;
    virtual ~MyBaseClass() override = default;

    REFLECT_PROPERTY(
        ReflectFields->myInt,
        ReflectFields->myFloat
        )
public:
    REFLECT_FIELDS_BEGIN(ReflectSerializer)
    int myInt = 0;
    float myFloat = 0.f;
    REFLECT_FIELDS_END(MyBaseClass)
};
```

이후 ImGui Begin(), End() 안에서  ImGuiDrawPropertys(); 맴버함수를 호출하면,

 등록된 맴버를 편집 가능하도록 표시해줍니다.

```cpp
    static MyBaseClass testClass;
    ImGui::PushID(this);
    ImGui::Begin("My Reflect Test");
    {
        testClass.ImGuiDrawPropertys();        
    }
    ImGui::End();
```

<img width="425" height="278" alt="image 1" src="https://github.com/user-attachments/assets/571b2165-90c1-452d-bcb1-d1d937eba9bf" />

또한 Property 객체를 통해 리플렉션이 아닌 일반 맴버들도 사용이 가능합니다.

```cpp
class MyBaseClass : 
    public ReflectSerializer
{
    USING_PROPERTY(MyBaseClass) //프로퍼티 사용시 선언 필요
public:
    MyBaseClass() = default;
    virtual ~MyBaseClass() override = default;

    REFLECT_PROPERTY(
        myDouble,
        myString,
        ReflectFields->myInt,
        ReflectFields->myFloat
        )

    GETTER(double, myDouble)
    { 
        return _double;
    }
    SETTER(double, myDouble) 
    { 
        _double = value;
    }
    PROPERTY(myDouble)

    GETTER(std::string_view, myString) 
    { 
        return _string; 
    }
    SETTER(std::string_view, myString) 
    { 
        _string = value.data(); 
    }
    PROPERTY(myString)

public:
    REFLECT_FIELDS_BEGIN(ReflectSerializer)
    int myInt = 0;
    float myFloat = 0.f;
    REFLECT_FIELDS_END(MyBaseClass)

private:
    double _double = 0.f;
    std::string _string = "";
};

```

<img width="425" height="278" alt="image" src="https://github.com/user-attachments/assets/7e5812ca-8eb4-4a10-a5b1-142cb854b69b" />


## 사용 가능한 REFLECT_PROPERTY() 타입들

내용은 ReflectHelper.h 헤더에 ReflectHelper::ImGuiDraw::Private::InputAuto에 정의되어 있습니다.

case가 정의되지 않은 타입을 넣으면 Warning 로그를 남깁니다.

### PROPERTY만 가능

- `std::string_view`
- `DirectX::SimpleMath::Vector2`
- `DirectX::SimpleMath::Vector3`
- `DirectX::SimpleMath::Vector4`

### **ReflectFields**만 가능

- `std::array`
- `std::vector`

### 모두 가능

- `int`
- `float`
- `double`
- `bool`
- `std::string`

## 고급

### SerializedReflectEvent() 함수

SerializedReflectFields()를 통해 직렬화를 하기 전에 호출해주는 이벤트함수입니다.

자동 직렬화를 지원하지 않는 타입들을 지원하는 컨테이너에 복사 후 직렬화 할때 사용됩니다.

```cpp
class MyBaseClass : 
    public ReflectSerializer
{
    USING_PROPERTY(MyBaseClass)
public:
    MyBaseClass() = default;
    virtual ~MyBaseClass() override = default;

    REFLECT_PROPERTY()

    /*
    직렬화 직전 자동으로 호출되는 이벤트 함수입니다.
    직접 override 해서 사용합니다.
    */
    virtual void SerializedReflectEvent() override;
    /*
    역직렬화 이후 자동으로 호출되는 이벤트 함수 입니다.
    직접 override 해서 사용합니다.
    */
    virtual void DeserializedReflectEvent() override;

public:
    REFLECT_FIELDS_BEGIN(ReflectSerializer)
    // DirectX::SimpleMath::Vector3 position; //지원 안함
    std::array<float, 3> position; //대체 컨테이너
    REFLECT_FIELDS_END(MyBaseClass)

public:
    DirectX::SimpleMath::Vector3 _position; //실제 사용할 맴버
};

void MyBaseClass::SerializedReflectEvent() 
{
    std::memcpy(ReflectFields->position.data(), &_position.x, sizeof(_position));
}
```

이제 직렬화를 시도합니다.

```cpp
void MyFunc()
{
    MyBaseClass base;

    base._position = Vector3{5.f, 5.f, 5.f};
    std::string serializedData = base.SerializedReflectFields(); //SerializedReflectEvent() 호출된 뒤 직렬화 반환함.
}
```

serializedData 에는 다음과 같은 직렬화 값이 담아집니다.

```json
{"position":[5.0,5.0,5.0]}
```

### DeserializedReflectEvent() 함수

DeserializedReflectFields()를 통한 역직렬화 이후 호출해주는 이벤트함수입니다.

리플렉션 필드에 담아진 데이터를 실제 사용할 타입으로 옮기는 용도로 사용합니다.

```cpp
class MyBaseClass : 
    public ReflectSerializer
{
    USING_PROPERTY(MyBaseClass)
public:
    MyBaseClass() = default;
    virtual ~MyBaseClass() override = default;

    REFLECT_PROPERTY()

protected:
    /*
    직렬화 직전 자동으로 호출되는 이벤트 함수입니다.
    직접 override 해서 사용합니다.
    */
    virtual void SerializedReflectEvent() override;
    /*
    역직렬화 이후 자동으로 호출되는 이벤트 함수 입니다.
    직접 override 해서 사용합니다.
    */
    virtual void DeserializedReflectEvent() override;

public:
    REFLECT_FIELDS_BEGIN(ReflectSerializer)
    // DirectX::SimpleMath::Vector3 position; //지원 안함
    std::array<float, 3> position; //대체 컨테이너
    REFLECT_FIELDS_END(MyBaseClass)

public:
    DirectX::SimpleMath::Vector3 _position; //실제 사용할 맴버
};

void MyBaseClass::SerializedReflectEvent() 
{
    std::memcpy(ReflectFields->position.data(), &_position.x, sizeof(_position));
}

void MyBaseClass::DeserializedReflectEvent() 
{
    _position = Vector3(ReflectFields->position.data());
}
```

역직렬화를 실행하면 std::array 형식의 position 값만 바뀌니, 실제 사용할 DirectX::SimpleMath::Vector3 _position에 값을 옮겨야 합니다.

```cpp
void MyFunc()
{
    MyBaseClass base;

    base._position = Vector3{5.f, 5.f, 5.f};
    std::string serializedData = base.SerializedReflectFields(); //SerializedReflectEvent() 호출된 뒤 직렬화 반환함.
    base.DeserializedReflectFields(serializedData);              //역직렬화 이후 DeserializedReflectEvent() 호출.
}
```

DeserializedReflectFields()가 자동으로 역직렬화 이후 DeserializedReflectEvent()를 호출하기 때문에 자동으로 _position에 값이 담기게 됩니다.

# 개요

`ReflectHelper`는 C++ 클래스의 멤버 변수들을 런타임에 순회하고, 그 정보를 이용해 직렬화(Serialization) 및 에디터 UI 생성을 자동화하는 리플렉션(Reflection) 시스템입니다.

개발자가 수동으로 직렬화 코드나 UI 코드를 작성하는 대신, 간단한 매크로를 사용하여 멤버 변수와 프로퍼티를 등록하면, 시스템이 자동으로 JSON 변환 및 ImGui UI 렌더링을 처리해 줍니다. 이 시스템의 핵심은 `ReflectSerializer` 추상 클래스입니다.

# 주요 개념

## 매크로 기반 리플렉션

C++은 기본적으로 리플렉션을 지원하지 않으므로, 매크로와 템플릿 메타프로그래밍을 이용해 유사한 기능을 구현합니다.

- **`REFLECT_FIELDS_BEGIN/END`**: 이 매크로 블록 안에 선언된 멤버 변수들은 `rfl::Field` 튜플로 묶여 컴파일 타임에 정보가 저장됩니다.
- **`applyReflectFields`**: 저장된 필드 정보를 바탕으로, 런타임에 각 멤버 변수의 이름(문자열)과 메모리 주소(`void*`)를 순회할 수 있는 기능을 제공합니다. 이것이 리플렉션 시스템의 핵심 동작 원리입니다.

## 고성능 JSON 직렬화 (`yyjson`)

데이터 직렬화 형식으로는 JSON을 사용하며, 내부적으로 C로 작성된 고성능 라이브러리인 `yyjson`을 직접 사용하여 속도를 극대화했습니다. `rfl` 라이브러리의 기본 직렬화 기능을 사용하는 대신, `applyReflectFields`로 멤버를 순회하며 `yyjson` API를 통해 직접 JSON 문서를 조립하거나 파싱합니다.

## TProperty와 에디터 연동

`TProperty`는 멤버 변수를 에디터에 노출시키기 위한 시스템입니다.

- **`GETTER/SETTER/PROPERTY`**: 이 매크로들은 특정 멤버 변수에 대한 접근자(Getter/Setter)와 그 정보를 담은 `TProperty` 객체를 생성하고, 이를 `_propertys` 맵에 등록합니다.
- **`REFLECT_PROPERTY`**: `_propertys` 맵에 등록된 프로퍼티 중 어떤 것을 에디터에 실제로 표시할지 최종적으로 결정하여 리플렉션 시스템에 등록합니다.
- **`ImGuiDrawPropertys`**: 이 함수는 등록된 프로퍼티들을 순회하며, 각 프로퍼티의 타입에 맞는 ImGui 위젯(예: `ImGui::InputInt`, `ImGui::Checkbox`)을 자동으로 렌더링합니다.

# 내부 구현 상세

## 멤버 순회 (`applyReflectFields`)

`rfl::fields<T>()`를 통해 클래스 `T`의 필드 정보를 담은 튜플을 가져온 뒤, `std::apply`와 템플릿 람다를 이용해 튜플의 각 원소(멤버 필드)에 대해 콜백 함수를 실행시키는 방식으로 구현됩니다.

```cpp
template <typename T, typename Func>
void ReflectSerializer::applyReflectFields(Func&& func)
{
    // 1. rfl::fields를 통해 클래스의 필드 정보를 튜플로 가져온다.
    const auto& fields = rfl::fields<T>();

    // 2. std::apply를 사용해 튜플의 모든 원소에 대해 람다 함수를 실행한다.
    std::apply(
        [&](auto&&... _field)
        {
            // 3. C++17 Fold Expression을 사용해 각 필드에 대해 작업을 반복한다.
            (
                [&](auto&& _f)
                {
                    // 4. 필드의 이름(c_str)과 데이터 포인터(void*)를 콜백 함수에 전달한다.
                    func(_f.name().c_str(), &(_f.get(*static_cast<T*>(this))));
                }(_field),
                ...);
        },
        fields);
}

```

## JSON 직렬화 (`SerializedReflectFields`)

`applyReflectFields`로 멤버를 순회하며 `yyjson` API를 통해 직접 JSON 객체를 만듭니다. 이는 `rfl`의 기본 `to_json`보다 더 빠르고 유연한 제어를 가능하게 합니다.

```cpp
std::string ReflectSerializer::SerializedReflectFields()
{
    // 1. yyjson 뮤터블 도큐먼트와 루트 객체 생성
    yyjson_mut_doc* doc = yyjson_mut_doc_new(NULL);
    yyjson_mut_val* root = yyjson_mut_obj(doc);
    yyjson_mut_doc_set_root(doc, root);

    // 2. applyReflectFields로 모든 멤버를 순회
    applyReflectFields(
        [&]<typename T>(const char* _name, T* _val)
        {
            // 3. 각 멤버의 타입에 맞는 yyjson_mut_val을 생성
            yyjson_mut_val* json_val = ReflectHelper::json::WriteObject(doc, *_val);
            // 4. 생성된 값을 루트 객체에 (key, value) 형태로 추가
            yyjson_mut_obj_add_val(doc, root, _name, json_val);
        });

    // 5. 완성된 JSON 객체를 문자열로 변환하여 반환
    char* json = yyjson_mut_write(doc, 0, NULL);
    std::string str = json;
    free(json);
    yyjson_mut_doc_free(doc);
    return str;
}

```

# Input Auto

`InputAuto.h`는 `ReflectHelper` 시스템의 핵심 구현부 중 하나로, 리플렉션으로 등록된 멤버 변수 및 프로퍼티를 ImGui 에디터 창에 자동으로 그려주는 역할을 합니다.

클래스의 멤버 변수 타입(`int`, `float`, `bool`, `Vector3`, `std::string` 등)을 컴파일 타임에 파악하여, 각 타입에 가장 적합한 ImGui 위젯(예: `ImGui::DragInt`, `ImGui::Checkbox`, `ImGui::ColorEdit4`)을 생성합니다. 이 기능 덕분에 개발자는 멤버 변수를 매크로로 등록하기만 하면, 별도의 UI 코드 없이도 에디터 인스펙터에서 즉시 편집할 수 있게 됩니다.

이 파일의 기능은 `ReflectSerializer::ImGuiDrawPropertys()` 함수를 통해 최종적으로 호출됩니다.

## 타입에 따른 UI 자동 생성

`InputAuto`의 핵심은 `if constexpr`를 활용한 템플릿 메타프로그래밍에 있습니다.

- **타입 분기**: 템플릿으로 전달받은 변수의 타입을 `std::is_same_v` 등으로 확인하여, `int`, `float`, `bool`, `std::string`, `Vector3`, `Color`, `enum` 등 각 타입에 맞는 코드를 컴파일 시점에 생성합니다.
- **ImGui 위젯 호출**: 각 타입 분기문 내부에서는 해당 타입에 가장 적절한 ImGui 함수(예: `ImGui::DragFloat3`, `ImGui::ColorEdit4`)를 호출하여 UI를 렌더링합니다.

## 컨테이너 지원

`std::vector`와 `std::array` 같은 컨테이너 타입도 지원합니다.

- 컨테이너 타입이 감지되면 `ImGui::TreeNodeEx`를 통해 접을 수 있는 UI를 생성합니다.
- 이후 컨테이너 내부를 순회하며 각 원소에 대해 `InputAuto` 함수를 재귀적으로 호출하여 UI를 그려줍니다.
- `std::vector`의 경우, `+`/ 버튼을 자동으로 추가하여 에디터에서 원소를 추가하거나 제거할 수 있는 기능도 제공합니다.

## 프로퍼티 및 커맨드 시스템 연동

- **프로퍼티 시스템**: `TProperty`로 래핑된 프로퍼티의 경우, Setter가 없는 읽기 전용(read-only) 프로퍼티는 `ImGui::BeginDisabled()`를 호출하여 UI를 비활성화 상태로 그립니다.
- **커맨드 시스템**: 에디터에서의 값 변경이 Undo/Redo 스택에 기록될 수 있도록, 값이 변경되는 시점에 `InputAutoCommand`를 생성하여 `UmCommandManager`에 전달하는 로직이 포함되어 있습니다.

## 사용법

이 헤더의 기능은 직접 호출하기보다는 `ReflectSerializer`를 통해 간접적으로 사용됩니다.

1. 리플렉션을 원하는 클래스가 `ReflectSerializer`를 상속받습니다.
2. `GETTER`, `SETTER`, `PROPERTY`, `REFLECT_PROPERTY` 매크로를 이용해 에디터에 노출할 프로퍼티를 등록합니다.
3. 에디터의 인스펙터 UI를 그리는 부분에서 해당 객체의 `ImGuiDrawPropertys()` 함수를 호출합니다.

```cpp
// PlayerController.h
class PlayerController : public Component
{
    USING_PROPERTY(PlayerController)
public:
    // 1. 프로퍼티 정의
    GETTER(float, Speed) { return ReflectFields->_speed; }
    SETTER(float, Speed) { ReflectFields->_speed = value; }
    PROPERTY(Speed)

    // 2. 에디터에 노출할 프로퍼티 등록
    REFLECT_PROPERTY(Speed)
protected:
    REFLECT_FIELDS_BEGIN(Component)
    float _speed = 10.0f;
    REFLECT_FIELDS_END(PlayerController)
};

// Editor.cpp (인스펙터 UI를 그리는 곳)
void Inspector::Draw(PlayerController* controller)
{
    // 3. ImGuiDrawPropertys() 호출 한 번으로 모든 프로퍼티 UI가 자동으로 그려짐
    controller->ImGuiDrawPropertys();
    // 결과: "Speed"라는 이름의 DragFloat 위젯이 인스펙터 창에 나타남
}

```

## 내부 구현 상세

`InputAuto` 템플릿 함수는 모든 타입에 대한 분기 처리를 포함하고 있어 코드가 매우 길지만, 핵심 아이디어는 아래와 같습니다.

```cpp
// InputAuto 함수의 일부 (Vector3 타입 처리 예시)
template <class T>
bool InputAuto(T& field, const InputAutoSetting& setting)
{
    // ...
    // value_type은 int, float, Vector3 등 실제 변수의 타입
    using value_type = std::remove_cvref_t<decltype(*value)>;

    // ...
    // 만약 타입이 Vector3 라면
    else if constexpr (isProperty && std::is_same_v<value_type, DirectX::SimpleMath::Vector3>)
    {
        // 1. 현재 값을 ImGui 위젯에 넣을 임시 변수에 복사
        DirectX::SimpleMath::Vector3 input = val;

        // 2. Vector3에 적합한 ImGui::DragFloat3 함수 호출
        isEdit = ImGui::DragFloat3(name,
            &input.x,
            setting._Vector3.v_speed,
            setting._Vector3.v_min,
            setting._Vector3.v_max,
            setting._Vector3.format.c_str(),
            setting._Vector3.flags);

        // 3. Setter가 있는 프로퍼티이고, 값이 수정되었다면 원본에 값을 다시 반영
        if constexpr (isProperty == false || isSetter == true)
        {
            if (isEdit)
            {
                val = input;
            }
            // 4. 수정이 완료된 시점에 Undo/Redo를 위한 커맨드 생성
            if (ImGui::IsItemDeactivatedAfterEdit())
            {
                result = true;
                // ... UmCommandManager.Do<InputAutoCommand>(...) 호출 ...
            }
        }
    }
    // ... (다른 타입들에 대한 처리) ...
}

```

# 편집 기록

## 25-08-12

- 편집 기록 추가
- InputAuto 설명 추가
- 문서 가독성 개선