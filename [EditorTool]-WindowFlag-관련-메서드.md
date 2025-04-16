[[Notion Link]](https://absorbing-sole-136.notion.site/EditorTool-WindowFlag-1d6c4d1318298055b21eec4ec3c90ca6)

`EditorTool`은 `ImGuiWindowFlags_NoCollapse`플래그가 독립적으로 항상 활성화 되어있습니다. 

따라서 사용자가 설정한 값이 `ImGuiWindowFlags_None`이어도 항상 `ImGuiWindowFlags_NoCollapse`은 플래그로서 항상 작동 중입니다.

***

# EditorTool::SetWindowFlag 메서드

해당 객체의 [ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/)를 설정합니다.


## 구문

```cpp
void SetWindowFlag(ImGuiWindowFlags flag);
```


## 매개변수

`ImGuiWindowFlags` flag

: [ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/) 플래그입니다.


## 반환 값

해당 메서드는 반환 값이 없습니다.

## 설명

`SetWindowFlag`는 해당 Gui의 Frame에 대한 플래그를 설정할 수 있습니다.


## 사용 예시

***

# EditorTool::AddWindowFlag 메서드

해당 객체의 [ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/)를 추가합니다.


## 구문

```cpp
void AddWindowFlag(ImGuiWindowFlags flag);
```


## 매개변수

`ImGuiWindowFlags` flag

: [ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/) 플래그입니다.


## 반환 값

해당 메서드는 반환 값이 없습니다.


## 설명

`SetWindowFlag`는 해당 Gui의 Frame에 대한 플래그를 추가할 수 있습니다.


## 사용 예시


***

# EditorTool::GetWindowFlag메서드

해당 객체의 [ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/)를 가져옵니다.


## 구문

```cpp
ImGuiWindowFlags GetWindowFlag();
```


## 매개변수

해당 메서드는 매개변수가 없습니다.


## 반환 값

`ImGuiWindowFlags`

: 해당 객체의 ImGui Window 플래그입니다.


## 설명


## 사용 예시


***


# 관련 문서

[[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-%ED%81%B4%EB%9E%98%EC%8A%A4)