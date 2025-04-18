# 설명

`EditorGui`클래스에서 `CallOrder`는 `호출 순서`입니다.

EditorModule은 내부에서 CallOrder값을 통해 Gui컨테이너가 종류별로 오름차순으로 정렬이 됩니다.

따라서 호출 순서 우선도를 지정하고 싶다면 보다 낮은 정수를 입력해서 조정할 수 있습니다.

또한 `EditorMenu`Gui도 `CallOrder`를 통해 그룹 내에서 정렬됩니다.

모든 객체의 CallOrder의 기본 값은 0입니다.

# 관련 메서드

## EditorMenu::SetCallOrder 메서드

### 구문

```cpp
void SetCallOrder(int i);
```


### 매개변수

`int` i

: `CallOrder`로 지정할 값입니다.


### 반환 값

해당 메서드는 반환 값이 없습니다.

### 설명

이 함수는 해당 객체의 `CallOrder`값을 지정할 수 있습니다.

### 사용 예시



## EditorMenu::GetCallOrder 메서드

### 구문

```cpp
int GetCallOrder ();
```

### 매개변수

해당 메서드는 매개변수가 없습니다.


### 반환 값

`int`
: 해당 객체의 `CallOrder`값 입니다.

### 설명

해당 함수는 호출 객체의 `CallOrder`값을 반환합니다.

### 사용 예시