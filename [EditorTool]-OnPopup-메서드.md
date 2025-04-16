Gui의 팝업 컨텍스트가 열려있을 때 호출되는 콜백 함수입니다.

사용자는 이 함수를 override하여 원하는 동작을 구현할 수 있습니다.


## 구문

```cpp
virtual void OnPopup();
```


## 매개변수

해당 메서드는 매개변수가 없습니다.


## 반환 값

해당 메서드는 반환 값이 없습니다.


## 설명

해당 함수는 `ImGui::Begin` 호출 직후에 호출됩니다.

DockNode의 탭에 마우스 오른쪽 버튼을 통해 생기는 팝업에 커스텀 기능을 추가할 수 있습니다.

모든 ~EditorTool`의 팝업 컨텍스트에는 `Close`와 `Lock`기능이 기본 제공됩니다.

![image](https://github.com/user-attachments/assets/4a793064-b4ad-4eda-ad75-58d0396263bc)

![20250414-0624-55 5025987](https://github.com/user-attachments/assets/a43b940b-89f1-41f0-bdd4-4e381b566ca6)


## 사용 예시

아래는 사용자 정의 팝업을 추가하고, 동작을 정의하는 예시입니다.

- 사용 예시
    
    ```cpp
    
    void EditorDebugView::OnPopup() 
    {
        ImGui::Separator();
    
        if (ImGui::MenuItem("Custom Item1"))
        {
            EEngineLogger& logger = Global::engineCore->EngineLogger;
            logger.Log(LogLevel::LEVEL_TRACE, "Custom Item1 Selected!");
        }
        if (ImGui::MenuItem("Custom Item2"))
        {
            EEngineLogger& logger = Global::engineCore->EngineLogger;
            logger.Log(LogLevel::LEVEL_TRACE, "Custom Item1 Selected2");
        }
    }
    ```

![20250414-0623-35 0470393](https://github.com/user-attachments/assets/19909f60-8e68-429a-bf91-cae3bc2937c0)


## 관련 문서

[[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-%ED%81%B4%EB%9E%98%EC%8A%A4)

[[Editor] Gui 생명주기(LifeCycle)](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle)