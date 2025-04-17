[[Notion Link]](https://absorbing-sole-136.notion.site/Editor-EditorMenu-1d4c4d13182980518b47c08ded4d01e4)

## 소개

![녹음 2025-04-17 105525](https://github.com/user-attachments/assets/1f2364ea-e5e4-4827-aa70-3cab6df4ac00)

`EditorMenu`는 에디터 상단에 메뉴를 계층적으로 Engine에 출력하기 위한 기본 클래스입니다.

에디터의 **Gui Menu**는 이 클래스를 상속받아 구현하고 등록해야 정상적으로 작동합니다.

`EditorMenu`는 경로 기반의 계층구조를 지원하며, 같은 계층에서의 **그룹화**, **정렬 순서**등을 조정 할 수 있습니다.

## 메서드

`EditorMenu`에는 다음과 같은 메서드가 있습니다.

| 메서드 | 설명 | 관련 문서 |
| --- | --- | --- |
| `OnStartGui()` | ImGui 장치 초기화 직후에 호출  | [Gui 생명주기 - OnStartGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |
| `OnEndGui()` | ImGui 장치 소멸 직전에 호출  | [Gui 생명주기 - OnEndGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |
| `OnTickGui()` | 활성화 여부와 상관 없이 매 틱마다 호출  | [Gui 생명주기 - OnTickGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |
| `OnMenu()` | 상위 메뉴가 열려있을 때 호출 | [[EditorTool] `OnPreFrame` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnPreFrame-%EB%A9%94%EC%84%9C%EB%93%9C) |

> **Etc.**
> 
[[EditorTool] DockLayout 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-DockLayout-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] WindowFlag 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-WindowFlag-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] Lock 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-Lock-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

## 설명

`EditorTool` 을 상속한 Gui클래스는 `ImGui::DockSpace`의 내부에서 `ImGui::Begin` 와 `ImGui::End`를 통해 프레임을 열고 닫습니다.

[ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/)를 통해 플래그를 바꿀 수 있도록 지원하지만, `ImGuiWindowFlags_NoCollapse`플래그는 독립적으로 항상 활성화 되어있습니다.
