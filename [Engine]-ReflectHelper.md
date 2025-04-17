# Notion Page
[ReflectHelper(Notion)](https://toothsome-diplodocus-209.notion.site/ReflectHelper-1d0ce05559d580169ad1dd98195d0314?pvs=4)

# ReflectHelper
- Source/Engine/ClassCore/ReflectHelper.h

Reflect-cpp 라이브러리를 랩핑해서, 클래스 상속관계 구조에서의 지원 및 TProperty 클래스와의 통합을 위한 헬퍼 모음 헤더입니다.

# 필독

이 시스템은 reflect-cpp 라이브러리를 사용합니다.

[https://github.com/getml/reflect-cpp](https://github.com/getml/reflect-cpp)

사용하기 이전에 먼저 vcpkg를 통해 reflect-cpp를 설치해주세요.

```cpp
vcpkg install reflectcpp
```

또한, 저희는 yaml형식을 사용하기 때문에 Reflect-cpp에서 추가적인 vcpkg 설치를 요구합니다.
```cpp
vcpkg install yaml-cpp
vcpkg install reflectcpp[yaml]
```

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

![image](https://github.com/user-attachments/assets/c2252ded-ebc7-49f0-a891-0938fa3105da)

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

![image 1](https://github.com/user-attachments/assets/d9203be2-da1e-4b4c-af75-687841c90618)

## 사용 가능한 REFLECT_PROPERTY() 타입들

내용은 ReflectHelper.h 헤더에 ReflectHelper::ImGuiDraw::Private::InputAuto에 정의되어 있습니다.

case가 정의되지 않은 타입을 넣으면 Warning 로그를 남깁니다.

### PROPERTY만 가능

- `std::string_view`
- `DirectX::SimpleMath::Vector2`
- `DirectX::SimpleMath::Vector3`
- `DirectX::SimpleMath::Vector4`

### ReflectFields만 가능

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