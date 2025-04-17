[[Notion Link]](https://absorbing-sole-136.notion.site/Editor-EditorTool-1d4c4d131829804c8669dccfb727dc41)

## 소개

![녹음 2025-04-17 110809](https://github.com/user-attachments/assets/556cc669-88b9-4029-b9ab-05482b532ef3)

`EditorTool`은 지정된 도킹 레이아웃에 도킹이 가능한 에디터 툴 Gui를 Engine에 출력하기 위한 기본 클래스입니다.

일반적으로, 에디터의 **Gui Tool**은 이 클래스를 상속받아 구현하고 등록해야 정상적으로 작동합니다.

`EditorTool`은 **도킹 레이아웃**, **멀티 윈도우 프로세스** 등의 기능을 지원하고, **각종 이벤트 콜백 함수**를 override할 수 있습니다.

## 구문
```cpp
class EditorTool : public EditorGui
```
EditorTool 클래스는 [EditorGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorGui-%ED%81%B4%EB%9E%98%EC%8A%A4) 클래스를 상속받아 만들어졌습니다.

## 메서드

`EditorTool`에는 다음과 같은 메서드가 있습니다.

| 메서드 | 설명 | 관련 문서 |
| --- | --- | --- |
| `OnStartGui()` | ImGui 장치 초기화 직후에 호출  | [Gui 생명주기 - OnStartGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |
| `OnEndGui()` | ImGui 장치 소멸 직전에 호출  | [Gui 생명주기 - OnEndGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |
| `OnTickGui()` | 활성화 여부와 상관 없이 매 틱마다 호출  | [Gui 생명주기 - OnTickGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |
| `OnPreFrame()` | `ImGui::Begin` 직전에 호출 | [[EditorTool] `OnPreFrame` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnPreFrame-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnFrame()` | `ImGui::Begin`과 `ImGui::End`사이에 호출 | [[EditorTool] `OnFrame` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnFrame-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnPostFrame()` | `ImGui::End` 직후에 호출 | [[EditorTool] `OnPostFrame` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnPostFrame-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnFocus()` | Gui 창이 활성화된 상태일 때 호 | [[EditorTool] `OnFocus` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnFocus-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnPopup()` | Popup 메뉴 열렸을 때 호출 | [[EditorTool] `OnPopup` 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-OnPopup-%EB%A9%94%EC%84%9C%EB%93%9C) |

> **Etc.**
> 
[[EditorTool] DockLayout 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-DockLayout-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] WindowFlag 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-WindowFlag-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] Lock 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-Lock-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

## 설명

`EditorTool`은 에디터 내의 메인 도킹 영역에서 `ImGui::Begin` 와 `ImGui::End`를 통해 프레임을 열고 닫습니다.

`EditorTool`을 상속하여 사용자가 클래스를 만들었다면 [EditorModule]()에게 등록 요청을 해야 합니다.

해당 객체가 정상적으로 등록이 되었다면 [Gui 생명주기](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle)에 맞춰서 객체가 업데이트 됩니다.

[ImGuiWindowFlags](https://pixtur.github.io/mkdocs-for-imgui/site/api-imgui/Flags---Enumerations/)를 통해 플래그를 바꿀 수 있도록 지원하지만, `ImGuiWindowFlags_NoCollapse`플래그는 독립적으로 항상 활성화 되어있습니다.
