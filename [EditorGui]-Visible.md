# 설명

`EditorGui`클래스에서 `Visible`은 렌더링 여부를 나타냅니다.

`Visible`을 활성화할 시 특정 이벤트 콜백 함수의 호출에 영향이 끼칠 수 있습니다. (참고: [Gui 생명주기](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle))

`EditorTool`클래스의 Gui도 우측 상단 X버튼을 눌러 닫으면 객체가 사라지는 것이 아닌 `Visible`값을 false로 만드는 것 입니다.

# 관련 메서드

## EditorMenu::SetVisible 메서드

### 구문

```cpp
void SetVisible(bool v);
```

### 매개변수

`bool` v

: `Visible` 여부입니다.


### 반환 값

해당 메서드는 반환 값이 없습니다.

### 설명

이 함수는 해당 객체의 `Visible`여부를 지정할 수 있습니다.

### 사용 예시

아래는 `Visible`값을 통해 EditorGui를 On/Off하는 예시입니다.


## EditorMenu::GetVisible 메서드

### 구문

```cpp
bool GetVisible ();
```

### 매개변수

해당 메서드는 매개변수가 없습니다.


### 반환 값

`bool`
: 해당 객체의 `Visible`여부 입니다.

### 설명

해당 함수는 호출 객체의 `Visible`여부를 반환합니다.

### 사용 예시