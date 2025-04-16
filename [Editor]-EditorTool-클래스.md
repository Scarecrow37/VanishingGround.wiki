`EditorTool`은 지정된 도킹 레이아웃에 도킹이 가능한 에디터 툴 Gui를 Engine에 출력하기 위한 기본 클래스입니다.

모든 에디터 툴은 이 클래스를 상속받아 구현되며, **프레임 단위의 GUI 갱신**, **도킹 레이아웃**, 팝업 **컨텍스트 메뉴** 등을 지원합니다.



## 메서드
`EditorTool`에는 다음과 같은 메서드가 있습니다.

| 메서드 | 설명 | 관련 문서 |
| --- | --- | --- |
| `OnPreFrame()` | GUI 프레임 시작 전 작업 수행 | [[EditorTool] `OnPreFrame` 메서드](%5BEditor%5D%20EditorTool%20%E1%84%8F%E1%85%B3%E1%86%AF%E1%84%85%E1%85%A2%E1%84%89%E1%85%B3%201d4c4d131829804c8669dccfb727dc41/%5BEditorTool%5D%20OnPreFrame%20%E1%84%86%E1%85%A6%E1%84%89%E1%85%A5%E1%84%83%E1%85%B3%201d5c4d131829807b9315fa0a0726e6ef.md) |
| `OnFrame()` | GUI 요소 렌더링 작업 수행 | [[EditorTool] `OnFrame` 메서드](%5BEditor%5D%20EditorTool%20%E1%84%8F%E1%85%B3%E1%86%AF%E1%84%85%E1%85%A2%E1%84%89%E1%85%B3%201d4c4d131829804c8669dccfb727dc41/%5BEditorTool%5D%20OnFrame%20%E1%84%86%E1%85%A6%E1%84%89%E1%85%A5%E1%84%83%E1%85%B3%201d5c4d1318298058a484f9c2c7f6f257.md) |
| `OnPostFrame()` | GUI 프레임 종료 후 작업 수행 | [[EditorTool] `OnPostFrame` 메서드](%5BEditor%5D%20EditorTool%20%E1%84%8F%E1%85%B3%E1%86%AF%E1%84%85%E1%85%A2%E1%84%89%E1%85%B3%201d4c4d131829804c8669dccfb727dc41/%5BEditorTool%5D%20OnPostFrame%20%E1%84%86%E1%85%A6%E1%84%89%E1%85%A5%E1%84%83%E1%85%B3%201d5c4d131829807fb747e5f0d630dd22.md) |
| `OnFocus()` | GUI 창이 활성화된 상태일 때의 동작 수행 | [[EditorTool] `OnFocus` 메서드](%5BEditor%5D%20EditorTool%20%E1%84%8F%E1%85%B3%E1%86%AF%E1%84%85%E1%85%A2%E1%84%89%E1%85%B3%201d4c4d131829804c8669dccfb727dc41/%5BEditorTool%5D%20OnFocus%20%E1%84%86%E1%85%A6%E1%84%89%E1%85%A5%E1%84%83%E1%85%B3%201d5c4d131829806096bffe7a4f43c22e.md) |
| `OnPopup()` | 팝업 컨텍스트 메뉴 렌더링 작업 수행 | [[EditorTool] `OnPopup` 메서드](%5BEditor%5D%20EditorTool%20%E1%84%8F%E1%85%B3%E1%86%AF%E1%84%85%E1%85%A2%E1%84%89%E1%85%B3%201d4c4d131829804c8669dccfb727dc41/%5BEditorTool%5D%20OnPopup%20%E1%84%86%E1%85%A6%E1%84%89%E1%85%A5%E1%84%83%E1%85%B3%201d5c4d13182980139bbdd727f4184d85.md) |

> **Etc.**
> 
[[EditorTool] DockLayout 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-DockLayout-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] WindowFlag 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-WindowFlag-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] Lock 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-Lock-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

## 설명

`EditorTool` 을 상속한 Gui클래스는 `ImGui::Begin` 와 `ImGui::End`를 통해 프레임을 열고 닫습니다.

[ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/)를 통해 플래그를 바꿀 수 있도록 지원하지만, `ImGuiWindowFlags_NoCollapse`플래그는 독립적으로 항상 활성화 되어있습니다.
