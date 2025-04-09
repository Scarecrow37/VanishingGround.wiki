# Notion Page
[Property (Notion)](https://toothsome-diplodocus-209.notion.site/TProperty-1d0ce05559d580dda15ddd565286e4df)

# TProperty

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
		_myFloat = value;
	}
private:
	float _myFloat = 0.f;
};
```

<aside>
💡

SETTER 함수 내에서 value는 SETTER 함수로 전달 받은 매개변수입니다.

</aside>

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

![image](https://github.com/user-attachments/assets/e02163c2-3e25-40da-b939-21b5c2e2b8f3)

## 주의사항

Setter에서 넘어오는 value는 +=, -=, /=, *= 연산자에 대응하는 값을 전달합니다.

즉 fields = value; 만 작성하면 자동으로 대입연산들이 생성됩니다.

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

프로퍼티 맴버의 주소를 직접 사용하지 말아야합니다.

외부 Input을 사용할때는 반드시 temp 변수를 거쳐서 사용해야 안전합니다.

```cpp
void ImGuiEdit(MyClass& cls)
{
		//bad
		ImGui::DragFloat("float Edit", &cls.FloatProperty); 
		
		//ok
		float temp = cls.FloatProperty; //get
		if (ImGui::DragFloat("float Edit", &temp)) //temp set
		{
			cls.FloatProperty = temp; //set
		}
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

![image 1](https://github.com/user-attachments/assets/faf0db10-d9b6-4e7a-a14f-009b46e1df30)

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

![image 2](https://github.com/user-attachments/assets/0fe0bd92-2807-464d-ad2d-620cd3283da9)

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

![image 3](https://github.com/user-attachments/assets/45133b2a-ea69-46d1-bab2-223971f9a60b)

자세한 내용은 ReflectHelper 문서에서 다룹니다.