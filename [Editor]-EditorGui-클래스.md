## 소개
`EditorGui`는 Gui 에디터를 제작하기 위해 필요한 공통적인 정보와 메서드를 모아둔 클래스입니다.

단독으로 쓰이지 않으며, 상속해서 사용하는 클래스입니다.

## 구문
```cpp
class EditorGui
```

## 메서드

`EditorGui`에는 다음과 같은 메서드가 있습니다.

| 메서드 | 설명 | 관련 문서 |
| --- | --- | --- |
| `OnStartGui()` | ImGui 장치 초기화 직후에 호출  | [Gui 생명주기 - OnStartGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |
| `OnEndGui()` | ImGui 장치 소멸 직전에 호출  | [Gui 생명주기 - OnEndGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |
| `OnTickGui()` | 활성화 여부와 상관 없이 매 틱마다 호출  | [Gui 생명주기 - OnTickGui](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle) |

> **Etc.**
> 
[[EditorTool] Label 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-DockLayout-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] WindowFlag 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-WindowFlag-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorTool] Lock 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorTool%5D-Lock-%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

## 설명

`EditorGui`클래스는 순수가상함수로 이루어져 절대 단독으로 쓰이지 못합니다.

일반적으로 `EditorGui`를 상속한 모든 관련 객체는 EditorModule이 관리하며 엔진에 동기적으로 업데이트 시켜줍니다.

# [EditorGui] Label


# [EditorGui] Visible


# [EditorGui] CallOrder

