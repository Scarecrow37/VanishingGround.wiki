# 소개
 Project **Vanishing Ground**에서 사용하는 C++ 언어의 Coding Conventions에 대해 정리한 Wiki입니다. 특정 Convention을 찾으실 때에는 **Ctrl + F**를 사용하면 좋습니다.

# 목표
 Project **Vanishing Ground**의 C++ Conventions의 목표는 다음과 같습니다.
## 가독성의 증대
 저희는 Team Project를 진행하면서 동료들의 코드를 읽거나 동료들에게 자신이 작성한 코드를 공유하며 소통하기를 바랍니다. 이러한 소통의 과정에서 서로의 코드가 마치 자신이 작성하는 것처럼 읽을 수 있다면 코드 분석 시간도 감소할 뿐더러 본질적인 기술적 대화에 더 많은 시간을 할애할 수 있고 더 나아가 동료의 코드를 신뢰함으로서 협업이 매끄럽게 진행되는 것을 기대할 수 있습니다.
## 수정의 용이
 동료가 작성한 코드를 수정해야 할 때가 올지도 모릅니다. 심지어 자신이 작성한 코드도 1-2달이 지나면 코드를 다시 분석하는 데에 많은 시간이 소요됩니다. Coding Convention은 자신 또는 동료가 작성한 코드를 다시 수정해야 할 경우 코드를 직관적으로 파악하고 빠르게 수정하여 버그를 해결하는 데에 원활하도록 도와줍니다.
## 예측 가능한 API
 체계적으로 작성된 Coding Convention은 API에 대하여 항상 Document를 참조하는 것이 아니라 해당 기능을 예측하게 도와주고 또한 API가 존재하는 지에 대한 여부도 Code 작성 시기에 확인 할 수 있도록 합니다. 이는 개발 속도를 빠르게 만들며 필요하나 존재하지 않는 API에 대한 빠른 피드백을 할 수 있도록 합니다.
## 원활한 디버깅
 좋은 Coding Convention은 디버깅을 수월하게 진행하도록 만든다고 믿습니다. 명시적 타입 작성, 좋은 명명 규칙, 함수 Signature의 일관성은 코드를 작성하고 사용할 때 뿐만 아니라 타입에 맞는 대입, 이름에 어울리는 값, 매개변수의 전달 등 Convention과 Data를 비교하며 디버깅을 진행할 수 있습니다.


***

# Naming
## Class
### 기본
|조건|접두사|규칙|접미사|
|:-:|:-:|:-:|:-:|
|Class|.|Pascal Case|.|

```cpp
class MyClass
{
    ...
}
```

## Struct
### 기본
|조건|접두사|규칙|접미사|
|:-:|:-:|:-:|:-:|
|Struct|.|Pascal Case|.|

```cpp
struct MyStruct
{
    ...
}
```

### 예외
|조건|접두사|규칙|접미사|
|:-:|:-:|:-:|:-:|
|Interface|I|Pascal Case|.|

```cpp
struct IMyInterface
{
    ...
}
```

## Variable
### 지역 변수
|조건|접두사|규칙|접미사|
|:-:|:-:|:-:|:-:|
|Local Variable|.|Camel Case|.|

```cpp
void Function()
{
    int myVariable;
}
```

### 매개 변수
|조건|접두사|규칙|접미사|
|:-:|:-:|:-:|:-:|
|Parameter|.|Camel Case|.|

```cpp
void SetMemberVariable(int myParameter)
{
    ...
}
```

### 비공개 멤버 변수
|조건|접두사|규칙|접미사|
|:-:|:-:|:-:|:-:|
|Private Member|_|Camel Case|.|

```cpp
class MyClass
{
    ...
private:
    int _myMember;
}
```

### 공개 멤버 변수
|조건|접두사|규칙|접미사|
|:-:|:-:|:-:|:-:|
|Public Member|.|Pascal Case|.|

```cpp
class MyClass
{
public:
    int MyMemeber;
    ...
}
```

```cpp
struct MyStruct
{
    int StructField;
}