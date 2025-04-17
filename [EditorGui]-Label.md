# 설명

`EditorGui`클래스에서 `Label`는 여러 의미로 사용됩니다.

`EditorMenu`에서의 `Label`은 그룹을 나타냅니다.

메뉴를 그룹화를 할 시 메뉴 Gui가 구분선을 통해 그룹을 구분하여 가시성이 높아집니다.

`EditorTool`에서의 `Label`은 해당 Gui의 이름을 나타냅니다.

때문에 `EditorTool`은 서로 `Label`중복을 허용하지 않습니다. `Label`이 중복될 시 의도하는 동작을 보장하지 못합니다.

# 관련 메서드

## EditorMenu::SetLabel 메서드

### 구문

```cpp
void SetLabel(std::string_view label);
```


### 매개변수

`std::string_view` label

: `Label`에 들어갈 값입니다.


### 반환 값

해당 메서드는 반환 값이 없습니다.

### 설명

이 함수는 해당 객체의 `Label`을 지정할 수 있습니다.

### 사용 예시

아래 사진은 `EditorMenu`에서의 `Label`을 통해 그룹을 `Group1`, `Group2`로 나눈 예시입니다. (구분선으로 그룹을 구분)

![image](https://github.com/user-attachments/assets/83c90768-5e4f-4b87-a13c-8c3a5310ea27)
![image](https://github.com/user-attachments/assets/6c52bb60-1c59-4e44-a4d5-fdc5b187c03b)

아래 사진은 `EditorTool`에서의 `Label`을 통해 탭 이름을 지정한 예시입니다.

![image](https://github.com/user-attachments/assets/4b0c4aea-79fa-45c1-a098-a5c60295b7a0)


## EditorMenu::GetLabel 메서드

### 구문

```cpp
const std::string& GetLabel();
```

### 매개변수

해당 메서드는 매개변수가 없습니다.


### 반환 값

`const std::string&`
: 해당 객체의 `Label`입니다.

### 설명

해당 함수는 호출 객체의 `Label`을 반환합니다.

### 사용 예시