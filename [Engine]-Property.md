# Notion Page
[Property (Notion)](https://toothsome-diplodocus-209.notion.site/TProperty-1d0ce05559d580dda15ddd565286e4df)

# TProperty
- Source/Engine/ClassCore/TProperty.hpp

C++의 Get, Set 함수를 대입연산자(=, -, -=, +=, *=, /=)를 통해 쉽게 호출하기 위한 템플릿 클래스 입니다.

# 사용법

## 선언

### #define USING_PROPERTY(class_name)

프로퍼티를 사용할 클래스는 이 매크로를 1회 클래스 내부에 선언해야합니다.

- class_name : 사용할 클래스

```cpp
#include "UmFramework.h"
class MyClass
{
		USING_PROPERTY(MyClass) //프로퍼티 사용시 필요함.
public:
		MyClass() = default;
		~MyClass() = default;
};
```

### #define GETTER(type, property_name)

프로퍼티의 Get 함수를 선언할때 사용합니다.

- type : GETTER의 타입입니다.
- property_name : 이 GETTER를 사용할 프로퍼티 맴버의 이름입니다.

```cpp
class MyClass
{
	USING_PROPERTY(MyClass) //프로퍼티 사용시 필요함.
public:
	MyClass() = default;
	~MyClass() = default;

	GETTER(float, FloatProperty)
	{
		std::cout << "Getter" << std::endl;
		return _myFloat;
	}

private:
	float _myFloat = 0.f;
};

```

### #define SETTER(type, property_name)

프로퍼티의 Set 함수를 선언할때 사용합니다.

- type : SETTER의 타입입니다.
- property_name  : 이 SETTER를 사용할 프로퍼티 맴버의 이름입니다.

```cpp
class MyClass
{
	USING_PROPERTY(MyClass) //프로퍼티 사용시 필요함.
public:
	MyClass() = default;
	~MyClass() = default;
	
	SETTER(float, FloatProperty)
	{
		std::cout << "Setter" << std::endl;	
		_myFloat = value; //SETTER 함수 내에서 value는 SETTER 함수로 전달 받은 매개변수입니다.
	}
private:
	float _myFloat = 0.f;
};
```

### #define GETTER_ONLY(type, property_name)

읽기 전용 프로퍼티를 선언할때 사용합니다.

- type : GETTER의 타입입니다.
- property_name : 이 GETTER를 사용할 프로퍼티 맴버의 이름입니다.

```cpp
class MyClass
{
	USING_PROPERTY(MyClass) //프로퍼티 사용시 필요함.
public:
	MyClass() = default;
	~MyClass() = default;

	GETTER_ONLY(float, ReadOnlyFloat)
	{
		return _myFloat;
	}
private:
	float _myFloat = 0.f;
};
```

### #define SETTER_ONLY(type, property_name)

쓰기 전용 프로퍼티를 선언할때 사용합니다.

- type : SETTER의 타입입니다.
- property_name  : 이 SETTER를 사용할 프로퍼티 맴버의 이름입니다.

```cpp
class MyClass
{
	USING_PROPERTY(MyClass) //프로퍼티 사용시 필요함.
public:
	MyClass() = default;
	~MyClass() = default;

	SETTER_ONLY(float, SetOnlyFloat)
	{
		std::cout << "Setter Only" << std::endl;
		_myFloat = value;
	}
private:
	float _myFloat = 0.f;
};
```

### #define PROPERTY(property_name)

프로퍼티 맴버를 선언할때 사용합니다.

- property_name : 프로퍼티의 이름

```cpp
class MyClass
{
	USING_PROPERTY(MyClass) //프로퍼티 사용시 필요함.
public:
	MyClass() = default;
	~MyClass() = default;

	GETTER_ONLY(float, ReadOnlyFloat)
	{
		std::cout << "Getter Only : " << _myFloat << std::endl;
		return _myFloat;
	}
	PROPERTY(ReadOnlyFloat)

	SETTER_ONLY(float, SetOnlyFloat)
	{
		std::cout << "Setter Only : " << value << std::endl;
		_myFloat = value;
	}
	PROPERTY(SetOnlyFloat)

	GETTER(float, FloatProperty)
	{
		std::cout << "Getter : " << _myFloat << std::endl;
		return _myFloat;
	}
	SETTER(float, FloatProperty)
	{
		std::cout << "Setter : " << value << std::endl;	
		_myFloat = value;
	}
	PROPERTY(FloatProperty)
private:
	float _myFloat = 0.f;
};
```

## 접근

이제 이 클래스의 인스턴스에서 프로퍼티를 대입 연산자로 사용할 수 있습니다.

```cpp
int main() 
{
	MyClass cls;
	cls.FloatProperty = 1.f;	//Setter 실행
	cls.FloatProperty += 1.f;	//Get + Set 실행
	cls.FloatProperty -= 1.f;	//Get - Set 실행
	cls.FloatProperty *= 1.f;	//Get * Set 실행
	cls.FloatProperty /= 1.f;	//Get / Set 실행
	float read = cls.FloatProperty; //Get 실행
	
	read = cls.ReadOnlyFloat;	
	//cls.ReadOnlyFloat = 1.f; //읽기전용은 Set 불가능. 에러.

	//read = cls.SetOnlyFloat; //쓰기전용은 Get 불가능. 에러.
	cls.SetOnlyFloat = 1.f; 
}
```

![image](https://github.com/user-attachments/assets/bdd89912-f058-41ca-a794-6ce38b7dd472)

## 주의사항

### 복합 대입 연산자

Setter에서 넘어오는 value는 +=, -=, /=, *= 연산자에 대응하는 값을 전달합니다.

즉 fields = value; 만 작성하면 자동으로 복합 대입 연산들이 생성됩니다.

```cpp
class MyClass
{
	USING_PROPERTY(MyClass) //프로퍼티 사용시 필요함.
public:
	MyClass() = default;
	~MyClass() = default;
	GETTER(float, FloatProperty)
	{
		std::cout << "Getter : " << _myFloat << std::endl;
		return _myFloat;
	}
	SETTER(float, FloatProperty)
	{
		std::cout << "Setter : " << value << std::endl;	
		_myFloat = value;
	}
	PROPERTY(FloatProperty)
private:
	float _myFloat = 0.f;
};

int main() 
{
	MyClass cls;
	cls.FloatProperty += 1.f;	//Setter value 매개변수에 기존 값 + 1을 전달합니다.
	cls.FloatProperty -= 1.f;	//Setter value 매개변수에 기존 값 - 1을 전달합니다.
	cls.FloatProperty *= 1.f;	//Setter value 매개변수에 기존 값 * 1을 전달합니다.
	cls.FloatProperty /= 1.f;	//Setter value 매개변수에 기존 값 / 1을 전달합니다.
}
```

### 프로퍼티 외부 입력

프로퍼티 맴버의 주소를 직접 사용하지 말아야 합니다.

외부 Input을 사용할때는 반드시 temp 변수를 거쳐서 사용해야 안전합니다.

```cpp
//클래스 생략
MyClass cls;

//bad
ImGui::DragFloat("float Edit", &cls.FloatProperty); 
		
//ok
float temp = cls.FloatProperty; //get
if (ImGui::DragFloat("float Edit", &temp)) //temp set
{
	cls.FloatProperty = temp; //set
}

```

## 고급

### 참조 타입 반환

call by ref가 필요한 크기가 큰 구조체들은 참조로 반환 할 수 있습니다.

```cpp
class ProTransform
{
	USING_PROPERTY(ProTransform) //프로퍼티 사용시 필요함.
public:
	GETTER(Vector3&, Position) //참조 반환
	{
		return _position;
	}
	SETTER(Vector3&, Position)
	{
		_position = value;
	}
	PROPERTY(Position) //실질적인 프로퍼티 선언
private:
	Vector3 _position;
};
```

또한 각 맴버의 데이터를 접근할려면 → 연산자를 사용할 수 있습니다.

```cpp
int main() 
{
	ProTransform tr;
	float x = tr.Position->x;
	float y = tr.Position->y;
	float z = tr.Position->z;

	tr.Position->x = 1.f;
	tr.Position->y = 2.f;
	tr.Position->z = 3.f;
}
```

SET 함수로만 값 쓰기를 허용하고 싶으면 const 참조 반환도 가능합니다.

```cpp
class ProTransform
{
	USING_PROPERTY(ProTransform) //프로퍼티 사용시 필요함.
public:
	GETTER(const Vector3&, Position) //const 참조 반환
	{
		return _position;
	}
	SETTER(const Vector3&, Position) //const 참조 반환
	{
		_position = value;
	}
	PROPERTY(Position) //실질적인 프로퍼티 선언
private:
	Vector3 _position;
};
```

이를 통해 각 맴버들을 읽기만 가능하고, SETTER로만 편집 가능하게 됩니다.

```cpp
int main() 
{
	ProTransform tr;
	float x = tr.Position->x;
	float y = tr.Position->y;
	float z = tr.Position->z;

	tr.Position->x = 1.f;	//에러! const 타입임.
	tr.Position->y = 2.f;	//에러! const 타입임.
	tr.Position->z = 3.f;	//에러! const 타입임.
}
```

# 필요 이유

## 가독성

기존 C++방식의 함수 사용 방법은 다음과 같이 사용해야 합니다.

```cpp
class MyTransform
{
public:
	void SetPosition(const Vector3& value)  //Set용 함수
	{
		std::cout << "Set Position : " << 
			value.x << ", " <<
			value.y << ", " <<
			value.z << std::endl;
		_position = value;
	}
	const Vector3& GetPosition()
	{
		std::cout << "Get Position!" << std::endl;
		return _position;
	}

private:
	Vector3 _position;
};

int main() 
{
	MyTransform tr;
	tr.SetPosition(Vector3(10, 10, 10));
	Vector3 vec = tr.GetPosition();
}
```

만약 더하는 함수가 필요하면 추가적인 함수를 작성해야합니다.

```cpp
class MyTransform
{
public:
	void SetPosition(const Vector3& value) //Set용 함수
	{
		std::cout << "Set Position : " << 
			value.x << ", " <<
			value.y << ", " <<
			value.z << std::endl;
		_position = value;
	}
	void AddPosition(const Vector3& value) //Add용 함수
	{
		SetPosition(GetPosition() + value); 
	}
	const Vector3& GetPosition()
	{
		std::cout << "Get Position!" << std::endl;
		return _position;
	}

private:
	Vector3 _position;
};

int main() 
{
	MyTransform tr;
	tr.SetPosition(Vector3(10, 10, 10));
	std::cout << std::endl;
	tr.AddPosition(Vector3(10, 10, 10));
}
```

![image 1](https://github.com/user-attachments/assets/51ba9f24-b55b-4889-86d2-d7906d2540cc)

이런 불편한 구조를 PROPERTY 매크로를 이용하면, 

operator 연산자를 통해 통합하여 축약해 사용할 수 있습니다.

```cpp
class ProTransform
{
	USING_PROPERTY(ProTransform) //프로퍼티 사용시 필요함.
public:
	GETTER(const Vector3&, Position)
	{
		std::cout << "Get Position!" << std::endl;
		return _position;
	}
	SETTER(const Vector3&, Position)
	{
		//value 키워드는 SETTER 내에서 매개변수로 전달 받은 값을 접근하는 키워드입니다. 
		std::cout << "Set Position : " <<
			value.x << ", " <<
			value.y << ", " <<
			value.z << std::endl;
		_position = value;
	}
	PROPERTY(Position) //실질적인 프로퍼티 선언
private:
	Vector3 _position;
};

int main() 
{
	ProTransform ptr;
	ptr.Position = Vector3(10, 10, 10);
	std::cout << std::endl;
	ptr.Position += Vector3(10, 10, 10);
}
```

![image 2](https://github.com/user-attachments/assets/f0de9895-4159-41c3-9bb9-041217d38e09)

## 엔진 에디터 통합 자동화와 자체 리플렉션

PROPERTY 매크로로 생성되는 TProperty 클래스는 TMP를 통해 자신의 타입 정보와 변수 이름을 메타데이터로 생성합니다.

이를 통해 ReflectHelper 헤더에 있는 매크로를 활용해 쉽게 ImGUI와 통합 할 수 있게됩니다.

```cpp

//엔진 Transform의 일부입니다.
class Transform : 
	public ReflectSerializer //REFLECT_PROPERTY를 사용을 위한 상속.
{
    USING_PROPERTY(Transform);
public:
    SETTER(const Vector3&, Position)
    {
        _isDirty  = true;
        _position = value;
    }
    GETTER(const Vector3&, Position) { return _position; }
    PROPERTY(Position)

    SETTER(const Quaternion&, Rotation)
    {
        _isDirty    = true;
        _rotation   = value;
        _eulerAngle = _rotation.ToEuler() * Mathf::Rad2Deg;
    }
    GETTER(const Quaternion&, Rotation) { return _rotation; }
    PROPERTY(Rotation)

    SETTER(const Vector3&, EulerAngle)
    {
        _isDirty    = true;
        _eulerAngle = value;
        Quaternion newRotation =
            Quaternion::CreateFromYawPitchRoll(_eulerAngle * Mathf::Deg2Rad);
        _rotation = newRotation;
    }
    GETTER(const Vector3&, EulerAngle) { return _eulerAngle; }
    PROPERTY(EulerAngle)

    SETTER(const Vector3&, Scale)
    {
        _isDirty = true;
        _scale   = value;
    }
    GETTER(const Vector3&, Scale) { return _scale; }
    PROPERTY(Scale)

		//리플렉션 함수들을 생성해줍니다.
    REFLECT_PROPERTY(
    Position, 
    EulerAngle,
    Scale)
private:
    bool       _isDirty;
    Vector3    _position;
    Quaternion _rotation;
    Vector3    _eulerAngle;
    Vector3    _scale;
}
```

에디터에서는 다음 프로퍼티들을 편집 가능 하도록 바로 출력해줍니다.

![image 3](https://github.com/user-attachments/assets/d75c0aec-d967-4f1d-a841-0219871fe336)

자세한 내용은 ReflectHelper 문서에서 다룹니다.

# 내부 구현

## TProperty

```cpp
template <typename owner_type, class getter, class setter>
class TProperty
{
public:
    static constexpr bool is_getter = !std::is_same_v<getter::Type, void>;
    static constexpr bool is_setter = !std::is_same_v<setter::Type, void>;

private:
    static_assert(is_getter || is_setter, "TProperty must have either a getter or a setter.");

    static constexpr bool is_same_type_get_set = std::is_same_v<getter::Type, setter::Type>;
    static constexpr bool is_only = is_getter != is_setter;
    static_assert(is_only || is_same_type_get_set, "The getter and setter have different types.");

    using getterType = std::conditional_t<is_getter, getter, char>;
    using setterType = std::conditional_t<is_setter, setter, char>;
public:
    using field_type = std::conditional_t<is_getter, typename getter::Type, typename setter::Type>;
    TProperty(
        owner_type* _this
    ) 
        :
        _propertyOwner(_this),
        type_id(typeid(field_type))
    {
        
    }

private:
    owner_type* _propertyOwner = nullptr;
    getterType _getter{};
    setterType _setter{};
    const type_info& type_id;

    field_type Getter() const
    {
        return _getter(_propertyOwner);
    }
    void Setter(const field_type& rhs)
    {
        _setter(_propertyOwner, rhs);
    }

public:
    //프로퍼티가 사용하는 field name
    inline static constexpr std::string_view name()
    {
        if constexpr (is_getter)
        {
            return std::string_view(getterType::name);
        }
        else
        {
            return std::string_view(setterType::name);
        } 
    }
    //프로퍼티가 사용하는 field typeid
    inline const type_info& type() const
    {
        return type_id;
    }
    //프로퍼티의 ptr
    inline auto* value()
    {
        return this;
    }

    //Read
    inline operator auto() const requires(is_getter)
    { 
        return this->Getter();
    }

    inline auto* operator->() requires ( std::is_pointer_v<owner_type> && is_getter)
    { 
        return this->Getter();
    }
    inline auto* operator->() requires (!std::is_pointer_v<owner_type> && std::is_reference_v<field_type> && is_getter)
    { 
        return &this->Getter();
    }

    //Write
    inline TProperty& operator=(const TProperty& rhs) requires (is_setter)
    {
        if (this != &rhs)
        {
            this->Setter(rhs.Getter());
        }
        return *this;
    }
    inline TProperty& operator=(const field_type& rhs) requires (is_setter)
    {
        this->Setter(rhs);
        return *this;
    }

    inline TProperty& operator+=(const TProperty& rhs) requires (is_setter)
    {
        if (this != &rhs)
        {
            this->Setter(this->Getter() + rhs.Getter());
        }
        return *this;
    }
    inline TProperty& operator+=(const field_type& rhs) requires (is_setter)
    {
        this->Setter(this->Getter() + rhs);
        return *this;
    }

    inline TProperty& operator-=(const TProperty& rhs) requires (is_setter)
    {
        if (this != &rhs)
        {
            this->Setter(this->Getter() - rhs.Getter());
        }
        return *this;
    }
    inline TProperty& operator-=(const field_type& rhs) requires (is_setter)
    {
        this->Setter(this->Getter() - rhs);
        return *this;
    }

    inline TProperty& operator*=(const TProperty& rhs) requires (is_setter)
    {
        if (this != &rhs)
        {
            this->Setter(this->Getter() * rhs.Getter());
        }
        return *this;
    }
    inline TProperty& operator*=(const field_type& rhs) requires (is_setter)
    {
        this->Setter(this->Getter() * rhs);
        return *this;
    }

    inline TProperty& operator/=(const TProperty& rhs) requires (is_setter)
    {
        if (this != &rhs)
        {
            this->Setter(this->Getter() / rhs.Getter());
        }
        return *this;
    }
    inline TProperty& operator/=(const field_type& rhs) requires (is_setter)
    {
        this->Setter(this->Getter() / rhs);
        return *this;
    }
};
```

TProperty class는 다음과 같은 3개의 타입 파라미터를 받습니다.

1. owner_type : 이 프로퍼티를 맴버변수로 사용할 클래스의 타입입니다.
2. getter : Get 맴버함수를 호출하기 위한 함수 객채 클래스의 타입입니다.
3. setter : Set 맴버함수를 호출하기 위한 함수 객체 클래스의 타입입니다.

해당 파라미터들의 정해진 클래스 규칙을 통해, 리플렉션을 위한 메타데이터 생성 및 템플릿 인스턴스화에 의한 프로퍼티 클래스가 생성됩니다.

## 컴파일 타임 상수

프로퍼티의 각 타입 파라미터별 다형성을 위해 다음과 같은 컴파일 타임 상수들이 존재합니다.

### is_getter, is_setter

```cpp
static constexpr bool is_getter = !std::is_same_v<getter::Type, void>;
static constexpr bool is_setter = !std::is_same_v<setter::Type, void>;
static_assert(is_getter || is_setter, "TProperty must have either a getter or a setter.");
```

getter, setter 파라미터로 전달받은 타입의 반환 값을 확인합니다.

해당 타입은 반드시 내부에 using Type을 선언해야하며, 이 타입은 Get, Set이 사용하는 실제 타입을 의미합니다.

만약 using Type = void; 면 사용하지 않는다는 의미이기 때문에 is_getter, is_setter 는 false; 가 됩니다.

또한 static_assert를 통해 get, set 둘다 존재하지 않는 프로퍼티는 인스턴스화가 불가능하도록 에러를 띄웁니다.

이 컴파일타임 상수로 requires를 판단하여 operator 연산자들을 판단합니다.

```cpp
//Read
inline operator auto() const requires (is_getter)
{ 
    return this->Getter();
}

//Write
inline TProperty& operator=(const TProperty& rhs) requires (is_setter)
{
    if (this != &rhs)
    {
        this->Setter(rhs.Getter());
    }
    return *this;
}
```

맴버 함수에서 requires를 사용해 해당 조건이 참이면 맴버 함수를 클래스에 포함하고, 거짓이면 제외합니다. is_getter, is_setter로 각 프로퍼티 함수의 존재 유무를 컴파일타임에 판단 가능하기 때문에,  Get 관련 연산자들만 포함시키거나, Set 관련 연산자들만 포함시켜 템플릿 클래스를 인스턴스화 하게 됩니다.

### is_same_type_get_set, is_only

```cpp
 static constexpr bool is_same_type_get_set = std::is_same_v<getter::Type, setter::Type>;
 static constexpr bool is_only = is_getter != is_setter;
 static_assert(is_only || is_same_type_get_set, "The getter and setter have different types.");
```

getter, setter가 둘다 존재할때 두 개의 타입이 다른 것을 방지하기 위한 컴파일 타임 상수입니다.

is_same_type_get_set 로 두개의 타입이 같은지 확인합니다.

읽기전용 or 쓰기전용 여부를 is_only로 확인합니다.

만약 is_only가 아닌데 is_same_type_get_set가 false면 getter, setter 타입이 다른거기 때문에 에러를 띄웁니다.

## using

```cpp
using getterType = std::conditional_t<is_getter, getter, char>;
using setterType = std::conditional_t<is_setter, setter, char>;
using field_type = std::conditional_t<is_getter, typename getter::Type, typename setter::Type>;
```

### getterType, setterType

is_getter, is_setter를 통해 사용하지 않는 함수객체는 char타입으로 재정의합니다. 

void 타입은 맴버번수로 선언이 불가능합니다. 

따라서 char 타입으로 선언해 메모리 패딩을 최소화합니다.

### field_type

getter, setter의 실제 타입을 재정의합니다.

## owner_type

Get, Set 함수는 맴버함수로 선언되기 때문에 이 프로퍼티가 선언되는 클래스를 owner_type으로 받아, 해당 인스턴스에 맴버함수를 호출 할 수 있도록 합니다.

따라서 이 TProperty 클래스는 owner_type* _propertyOwner를 맴버변수로 들고 있고, 해당 _propertyOwner의 맴버함수 Get, Set을 호출하게 됩니다.

```cpp
//해당 오너를 이용해 맴버함수를 호출합니다.
//생성자에서 초기화 합니다.
owner_type* _propertyOwner = nullptr; 
```

## getter, setter

```cpp
 //using으로 재정의한 타입의 함수객체 맴버변수를 선언합니다.
 getterType _getter{}; 
 setterType _setter{};
 
//해당 함수객체를 이용해 get, set 함수를 호출해줍니다.
field_type Getter() const requires(is_getter)
{
    return _getter(_propertyOwner);
}
void Setter(const field_type& rhs) requires(is_setter)
{
    _setter(_propertyOwner, rhs);
}
```

using으로 판별한 실제 함수 객체를 맴버변수에 선언하고, requires로 해당 함수 객체를 호출하도록 조건부 컴파일을 실행합니다.

## 리플렉션 데이터

ReflectionHelper에 있는 InputAuto(); 함수를 사용하기 위한 메타데이터입니다. 다음과 같은 함수들이 구현되어있어야 합니다.

1. name() 변수 이름입니다.
2. value() 이 객체의 주소입니다. (this)
3. type() 이 클래스의 type_info 객체입니다 typeid(*this)

### name()

getter, setter가 존재하면 해당 구조체는 내부에 static constexpr const char* 형식의 문자열로 프로퍼티의 이름을 가지고 있게 됩니다.

이 이름을 컴파일타임에 가져올 수 있도록 프로퍼티에 constexpr 함수를 정의했습니다.

```cpp
 inline static constexpr std::string_view name()
 {
     if constexpr (is_getter)
     {
         return std::string_view(getterType::name);
     }
     else
     {
         return std::string_view(setterType::name);
     } 
 }
```

### value()

반환타입 auto*를 활용하여 this를 반환하도록 하였습니다.

```cpp
    inline auto* value()
    {
        return this;
    }
```

### type()

typeid(field_type*)를 매번 실행하는게 아니라 const type_info& type_id;를 맴버변수로 두고, 생성자에서 typeid(*field_type)로 초기화해서 바로 반환 가능하도록 했습니다

```cpp
    TProperty(
        owner_type* _this
    ) 
        :
        _propertyOwner(_this),
        type_id(typeid(field_type)) //생성자에서 초기화
    {
        
    }    
      
    //맴버 변수
    const type_info& type_id;
    
    //프로퍼티가 사용하는 field typeid
    inline const type_info& type() const
    {
        return type_id;
    }
```

## USING_PROPERTY

```cpp
//프로퍼티 사용시 1회 포함
#define USING_PROPERTY(class_name)                                                             \
using property_class_type = class_name;                                                        
```

이 클래스의 이름을 프로퍼티용으로 재정의합니다.

이후 GETTER 매크로와 SETTER매크로로 생성되는 함수객체의 _this 타입을 일반화 하기위한 재정의입니다.

## GETTER

```cpp
#define GETTER(type, property_name)                                                            \
struct property_name##_property_getter_struct                                                  \
{                                                                                              \
    using Type = type;                                                                         \
    static constexpr const char* name = #property_name;                                        \
    inline type operator()(property_class_type* _this) const                                   \
    {                                                                                          \
        return _this->property_name##_property_getter();                                       \
    }                                                                                          \
};                                                                                             \
type property_name##_property_getter()
```

매크로로 필요한 GETTER 함수객체의 선언 및 리플렉션용 메타데이터를 정의합니다. 

함수객체에서 호출하는 맴버함수를 선언해 바로 작성 가능하도록 합니다.

property_name##_property_getter_struct 는 TProperty의 getter 파라미터로 사용됩니다.

## SETTER

```cpp
#define SETTER(type, property_name)                                                            \
struct property_name##_property_setter_struct                                                  \
{                                                                                              \
    using Type = type;                                                                         \
    static constexpr const char* name = #property_name;                                        \
    inline void operator()(property_class_type* _this, const std::remove_cvref_t<type>& value) \
    {                                                                                          \
        _this->property_name##_property_setter(value);                                         \
    }                                                                                          \
};                                                                                             \
void property_name##_property_setter(const std::remove_cvref_t<type>& value)
```

매크로로 필요한 SETTER 함수객체의 선언 및 리플렉션용 메타데이터를 정의합니다.

함수객체에서 호출하는 맴버함수를 선언해 바로 작성 가능하도록 합니다.

property_name##_property_setter_struct 는 TProperty의 setter 파라미터로 사용됩니다.

## GETTER_ONLY, SETTER_ONLY

```cpp
#define GETTER_ONLY(type, property_name)                                                       \
using property_name##_property_setter_struct = property_void_type;                             \
GETTER(type, property_name)               

#define SETTER_ONLY(type, property_name)                                                       \
using property_name##_property_getter_struct = property_void_type;                             \
SETTER(type, property_name)   
```

사용안하는 타입을 property_void_type으로 재정의한 뒤, 사용할 타입만 매크로를 선언합니다.

property_void_type 타입은 다음과 같이 정의되어 있어서 TProperty에서 사용을 안하겠다는 의미가 됩니다.

```cpp
struct property_void_type
{
    using Type = void; //TProperty의 getter 또는 setter에 전달되면 사용 유무가 false가 됩니다.
};
```

## PROPERTY

```cpp
#define PROPERTY(property_name)                                                                \
TProperty<property_class_type, property_name##_property_getter_struct, property_name##_property_setter_struct> property_name{this};                \
using property_name##_property_t = TProperty<property_class_type, property_name##_property_getter_struct, property_name##_property_setter_struct>;  
```

TProperty의 선언을 해줍니다. 생성자에 this를 넘겨 초기화를 하고, 자동으로 property_name 규칙에 정의된 함수 객체를 파라미터로 넘겨 TMP 클래스를 정의합니다.