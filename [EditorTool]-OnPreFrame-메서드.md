[[Notion Link]](https://absorbing-sole-136.notion.site/EditorTool-OnPreFrame-1d5c4d131829807b9315fa0a0726e6ef)

Gui의 Frame이 열리기 직전에 호출되는 콜백 함수입니다.

사용자는 이 함수를 override하여 원하는 동작을 구현할 수 있습니다.


## 구문

```cpp
virtual void OnPreFrame();
```


## 매개변수

해당 메서드는 매개변수가 없습니다.


## 반환 값

해당 메서드는 반환 값이 없습니다.


## 설명

해당 함수는 `ImGui::Begin` 호출 직전에 호출됩니다.

사용자는 해당 함수를 override하여 재정의할 수 있습니다.

Frame이 열리기 직전에 스타일 변경이나 초기화가 필요한 경우 이 함수에서 구현합니다.


## 사용 예시


## 관련 문서

[[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-%ED%81%B4%EB%9E%98%EC%8A%A4)

[[Editor] Gui 생명주기(LifeCycle)](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle)