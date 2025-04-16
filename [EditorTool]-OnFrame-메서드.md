[[Notion Link]](https://absorbing-sole-136.notion.site/EditorTool-OnFrame-1d5c4d1318298058a484f9c2c7f6f257)

Gui의 Frame이 열린 직후에 호출되는 콜백 함수입니다.

사용자는 이 함수를 override하여 원하는 동작을 구현할 수 있습니다.


## 구문

```cpp
virtual void OnFrame();
```


## 매개변수

해당 메서드는 매개변수가 없습니다.


## 반환 값

해당 메서드는 반환 값이 없습니다.


## 설명

이 함수는 `ImGui::Begin` 호출 직후에 실행됩니다.

사용자는 이 함수를 override하여 원하는 동작을 구현할 수 있습니다.

`OnFrame` 메서드가 종료되면 `ImGui::End`가 호출되어 프레임이 닫힙니다.


## 사용 예시

아래는 기본적인 Gui 위젯을 출력하는 예시입니다.

- 사용 예시
    
    ```cpp
    void  EditorSceneView::OnFrame()
    {
        ImGui::Text("Test Text");
        ImGui::Button("Test Button");
        ImGui::BeginChild("Child", ImVec2(200, 200), true, ImGuiWindowFlags_None);
        if (ImGui::TreeNodeEx("TreeNode", ImGuiTreeNodeFlags_DefaultOpen))
    		{
    		    ImGui::Text("Test Text");
    		    ImGui::Button("Test Button");
    		    ImGui::TreePop();
    		}
        ImGui::EndChild();
    }
    ```
    
    ![](https://absorbing-sole-136.notion.site/image/attachment%3Ab7cb4a60-128c-431a-bec0-d5e86e6976ee%3Aimage.png?table=block&id=1d5c4d13-1829-803c-9b37-e8f8792eb903&spaceId=77704db0-765d-4d32-9a39-c151d8eef7e1&width=860&userId=&cache=v2)
    

## 관련 문서

[[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-%ED%81%B4%EB%9E%98%EC%8A%A4)

[[Editor] Gui 생명주기(LifeCycle)](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle)