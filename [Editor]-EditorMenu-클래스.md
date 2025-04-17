[[Notion Link]](https://absorbing-sole-136.notion.site/Editor-EditorMenu-1d4c4d13182980518b47c08ded4d01e4)

## 소개

![녹음 2025-04-17 105525](https://github.com/user-attachments/assets/1f2364ea-e5e4-4827-aa70-3cab6df4ac00)

`EditorMenu`는 에디터 상단에 메뉴를 계층적으로 Engine에 출력하기 위한 기본 클래스입니다.

에디터의 **Gui Menu**는 이 클래스를 상속받아 구현하고 등록해야 정상적으로 작동합니다.


모든 에디터 툴은 이 클래스를 상속받아 구현되며, 메뉴의 그룹화

## 메서드

`EditorTool`에는 다음과 같은 메서드가 있습니다.

| 메서드 | 설명 | 관련 문서 |
| --- | --- | --- |
| `OnPreFrame()` | GUI 프레임 시작 전 작업 수행 | [[EditorTool] `OnPreFrame` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnPreFrame-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnFrame()` | GUI 요소 렌더링 작업 수행 | [[EditorTool] `OnFrame` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnFrame-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnPostFrame()` | GUI 프레임 종료 후 작업 수행 | [[EditorTool] `OnPostFrame` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnPostFrame-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnFocus()` | GUI 창이 활성화된 상태일 때의 동작 수행 | [[EditorTool] `OnFocus` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnFocus-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnPopup()` | 팝업 컨텍스트 메뉴 렌더링 작업 수행 | [[EditorTool] `OnPopup` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnPopup-%EB%A9%94%EC%84%9C%EB%93%9C) |

> **Etc.**
> 
[[EditorTool] DockLayout 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-DockLayout-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] WindowFlag 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-WindowFlag-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] Lock 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-Lock-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

## 설명

`EditorTool` 을 상속한 Gui클래스는 `ImGui::DockSpace`의 내부에서 `ImGui::Begin` 와 `ImGui::End`를 통해 프레임을 열고 닫습니다.

[ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/)를 통해 플래그를 바꿀 수 있도록 지원하지만, `ImGuiWindowFlags_NoCollapse`플래그는 독립적으로 항상 활성화 되어있습니다.
