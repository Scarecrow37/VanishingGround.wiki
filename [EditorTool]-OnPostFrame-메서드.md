Gui의 Frame이 닫힌 직후에 호출되는 콜백 함수입니다.

사용자는 이 함수를 override하여 원하는 동작을 구현할 수 있습니다.


## 구문

```cpp
virtual void OnPostFrame();
```


## 매개변수

해당 메서드는 매개변수가 없습니다.


## 반환 값

해당 메서드는 반환 값이 없습니다.


## 설명

해당 함수는 `ImGui::Begin` 호출 직후에 호출됩니다.

사용자는 해당 함수를 override하여 재정의할 수 있습니다.

Frame 내부에 구현될 Editor관련 세부 항목을 해당 함수를 재정의하여 구현합니다.


## 사용 예시


## 관련 문서

[[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-%ED%81%B4%EB%9E%98%EC%8A%A4)

[[Editor] Gui 생명주기(LifeCycle)](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D#gui-%EC%83%9D%EB%AA%85%EC%A3%BC%EA%B8%B0lifecycle)