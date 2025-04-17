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
| `OnStartGui()` | ImGui 장치 초기화 직후에 호출  | [[EditorGui] OnStartGui 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-OnStartGui-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnEndGui()` | ImGui 장치 소멸 직전에 호출  | [[EditorGui] OnEndGui 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-OnEndGui-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnTickGui()` | 활성화 여부와 상관 없이 매 틱마다 호출  | [[EditorGui] OnTickGui 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-OnTickGui) |

> **Etc.**
>
[[EditorGui] Label 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-Label#%EA%B4%80%EB%A0%A8-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorGui] Visible 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-Visible#editormenusetvisible-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorGui] CallOrder 관련 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-CallOrder#editormenusetcallorder-%EB%A9%94%EC%84%9C%EB%93%9C)

## 설명

`EditorGui`클래스는 순수 가상 함수로 이루어져 단독으로 쓰이지 못하고 상속하여 사용합니다.

일반적으로 `EditorGui`를 상속한 모든 관련 객체는 EditorModule이 관리하며 엔진에 동기적으로 업데이트 시켜줍니다.

## 관련 문서

[[Editor] EditorMenu 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorMenu-클래스)

[[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-클래스)

[[EditorGui] OnStartGui 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-OnStartGui-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorGui] OnEndGui 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-OnEndGui-%EB%A9%94%EC%84%9C%EB%93%9C)

[[EditorGui] OnTickGui 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-OnTickGui) 

[[EditorGui] Label](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-Label)

[[EditorGui] Visible](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-Visible)

[[EditorGui] CallOrder](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditorGui%5D-CallOrder)

