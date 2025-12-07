# Preview
![Animation_0](https://github.com/user-attachments/assets/9e1ef09e-249e-4567-9189-403da6018ce8)


이 문서는 Editor 클래스 제작에 도움을 주기 위한 기초 가이드입니다.

[Editor Tool 생성](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-Tutorial/_edit#editortool%EC%83%9D%EC%84%B1)

[Editor Menu 생성](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-Tutorial/_edit#editormenu%EC%83%9D%EC%84%B1)

# `EditorTool`생성

## 1. 클래스 생성

아래 예시는 에디터에 사용자 정의 GuiTool을 만들고 기본적인 내용을 출력하는 샘플 예시입니다. 자세한 사항은 [[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-클래스)문서를 참고하세요.

먼저, 클래스를 생성하고 `EditorTool` 클래스를 상속하고 생성자를 정의합니다.

```cpp
// MySampleEditorTool.h
class MySampleEditorTool : public EditorTool
{
public:
    MySampleEditorTool();
    virtual ~MySampleEditorTool();
};
```

## 2. 생성자 구현

<details>
 <summary>초기 도킹 레이아웃 설정</summary>

ㅡ

```cpp
// MySampleEditorTool.cpp
MySampleEditorTool::MySampleEditorTool() 
{
    /* 필수 구현 항목*/
    SetLabel("MySampleTool");               // 툴 이름

    /* 선택적 옵션 */
    SetDockLayout(DockLayout::RIGHT);       // 초기 도킹 레이아웃 영역
    SetCallOrder(0);                        // 호출 순서 (0일시 생략 가능)
    SetWindowFlag(ImGuiWindowFlags_None);   // 윈도우 플래그 (ImGuiWindowFlags_NoCollapse는 항상 활성화)
}
```

위 코드로 설정된 Tool 속성은 다음과 같습니다.

`Label`: MySampleTool

`DockLayout`: DockLayout::RIGHT

`CallOrder`: 0 

`WindowFlag`: ImGuiWindowFlags_None (ImGuiWindowFlags_None이면 생략 가능)

</details>

<details>
 <summary>초기 사이즈, 위치 설정</summary>

ㅡ

사이즈, 크기는 도킹 레이아웃을 지정할 시 무시됩니다.

또한 이미 시스템 파일에 객체의 데이터가 저장이 되어있는 시점에도 무시됩니다.

```cpp
// MySampleEditorTool.cpp
MySampleEditorTool::MySampleEditorTool() 
{
    /* 필수 구현 항목*/
    SetLabel("MySampleTool");               // 툴 이름

    /* 선택적 옵션 */
    SetSize(ImVec2(500, 300));              // 초기 사이즈 
    SetPos(ImVec2(300, 100));               // 초기 위치 
    SetCallOrder(0);                        // 호출 순서 (0일시 생략 가능)
    SetWindowFlag(ImGuiWindowFlags_None);   // 윈도우 플래그 (ImGuiWindowFlags_NoCollapse는 항상 활성화)
}
```

위 코드로 설정된 Tool 속성은 다음과 같습니다.

`Label`: MySampleTool

`Size`: 500, 300

`Position`: 300, 100 

`WindowFlag`: ImGuiWindowFlags_None (ImGuiWindowFlags_None이면 생략 가능)

</details>

## 3. EditorModule에 등록

main함수에서 EditorModule에 등록합니다.

```cpp
//에디터 매니저 등록 (이미 등록되어 있다면 상관 없습니다.)
EditorModule* _editorManager = AddModule<EditorModule>();

// 만든 EditorModule에 MySampleEditorTool 등록
_editorManager->RegisterEditorObject<MySampleEditorTool>();
```

위 코드를 추가하고 실행하여 해당 Tool이 뜨는지 확인합니다.

![image](https://github.com/user-attachments/assets/fbc639b8-dfa5-4942-80e3-8f3b6fcb935c)

## 4. 내부 동작 구현

클래스에 `OnFrame`함수와 `OnPopup`을 추가하고 구현합니다.

```cpp
// MySampleEditorTool.h
class MySampleEditorTool : public EditorTool
{
public:
    MySampleEditorTool();
    virtual ~MySampleEditorTool();

public:
    /* Begin 호출 시 호출 */
    virtual void OnFrame();

    /* PopUp창 호출 성공 시 호출 */
    virtual void OnPopup();
};

// MySampleEditorTool.cpp
void MySampleEditorTool::OnFrame() 
{
    ImGuiHelper::TooltipMarker("MySampleTool");
    ImGui::Text("Hello, World!");
    ImGuiHelper::LoadingSpinner(10.0f, ImVec4(1.0f, 1.0f, 0.0f, 1.0f));
}

void MySampleEditorTool::OnPopup() 
{
    if (ImGui::MenuItem("Sample1"))
    {
        UmEngineLogger.Log(LogLevel::LEVEL_DEBUG, "Clicked Sample1");
    }
    if (ImGui::MenuItem("Sample2"))
    {
        UmEngineLogger.Log(LogLevel::LEVEL_DEBUG, "Clicked Sample2");
    }
}
```

![녹음 2025-04-18 130009](https://github.com/user-attachments/assets/46a2e53c-b2c6-4d07-b5dc-6f96587f20ca)

# `EditorMenu`생성