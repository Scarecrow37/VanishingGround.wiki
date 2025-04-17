# 설명

![image](https://github.com/user-attachments/assets/94672ee6-3233-434b-8c68-dede7aebc1e9)

`EditorMenu`클래스에서 Path는 메뉴 노드의 계층을 나타냅니다.

윈도우의 파일 시스템의 경로와 유사한 시스템 구조를 가지고 제작했기 때문에 윈도우 디렉터리 경로와 비슷하게 사용하면 됩니다.

경로만으로 관리하기 때문에 협업 시 타 클래스에 침범할 상황이 적어져 충돌 상황을 줄일 수 있습니다.

# 관련 메서드

## EditorMenu::SetPath 메서드

### 구문

```cpp
void SetPath (std::string_view path);
```


### 매개변수

`std::string_view` path

: 메뉴의 계층 경로입니다.


### 반환 값

해당 메서드는 반환 값이 없습니다.

### 설명

이 함수는 해당 메뉴의 계층을 지정할 수 있습니다.

해당 함수는 생성자 내부에서 호출해야 적용이 되며, 이후엔 호출해도 의미가 없습니다.


### 사용 예시

아래는 경로를 지정해 Scene->Sample 메뉴 컨테이너 내에서 메뉴를 띄우는 예시입니다.

- 사용 예시
    
```cpp
class SampleMenu : public EditorMenu
{
public:
    SampleMenu()
    {
        SetCallOrder(-1);
        SetPath("Scene/Sample");
    }
    virtual ~SampleMenu() = default;

public:
    virtual void OnMenu() override
    {
        if (ImGui::MenuItem("Sample1"))
        {
            // do something
        }
    }
};
```
    
![image](https://github.com/user-attachments/assets/addab9be-e7d7-4956-a504-7fe2cdc1bae5)


## EditorMenu::GetPath 메서드

### 구문

```cpp
const std::string& GetPath();
```

### 매개변수

해당 메서드는 매개변수가 없습니다.


### 반환 값

`const std::string&`
: 해당 메뉴의 경로입니다.

### 설명

해당 함수는 호출 객체의 계층 경로를 반환합니다. 

### 사용 예시