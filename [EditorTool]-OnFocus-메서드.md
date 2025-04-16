Gui가 포커스 상태일 때 매 틱마다 호출되는 콜백 함수입니다.

사용자는 이 함수를 override하여 원하는 동작을 구현할 수 있습니다.


## 구문

```cpp
virtual void OnFocus();
```


## 매개변수

해당 메서드는 매개변수가 없습니다.


## 반환 값

해당 메서드는 반환 값이 없습니다.


## 설명

해당 함수는 `ImGui::Begin` 호출 직후에 호출됩니다.

사용자는 해당 함수를 override하여 재정의할 수 있습니다.


## 사용 예시

아래는 InspectorView가 포커스 상태일 때 매 틱마다 로그를 남기는 예시입니다.

- 사용 예시
    
    ```cpp
    void EditorInspectorView::OnFocus()
    {
        EEngineLogger& logger = Global::engineCore->EngineLogger;
        logger.Log(LogLevel::LEVEL_TRACE, "EditorInspectorView Focused!");
    }
    ```
    
    ![20250414-0613-27 6730414](https://github.com/user-attachments/assets/8c39c16d-fd31-4e73-b673-a5ebce373b76)


Gui의 포커스 상태를 지정하고 싶다면`ImGui::SetWindowFocus(const char*)` 메서드를 통해 해당 객체에 대한 포커스를 지정할 수 있습니다.

- 사용 예시
    
    ```cpp
     // 외부에서 특정 Tool에 대한 포커싱 설정
     if (ImGui::Button("Focus Logger"))
     {
         EditorLogsTool* tool = Global::editorManager->GetEditorObject<EditorLogsTool>();
         const char* label = tool->GetLabel().c_str();
         ImGui::SetWindowFocus(label);
     }
    ```
    ![20250414-0616-31 9967632](https://github.com/user-attachments/assets/70d54336-11e8-4fcb-9dfd-14517baf97f4)



---

## 관련 문서

[[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-%ED%81%B4%EB%9E%98%EC%8A%A4)

[[Editor] Gui 생명주기(LifeCycle)](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle)