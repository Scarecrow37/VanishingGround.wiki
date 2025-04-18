## 소개
`IEditorObject`는 특정 객체에 대해서 Editor의 일부 이벤트에 대한 동작을 roverride할 수 있는 메서드를 제공합니다.

일반적으로 `InspectorTool`에 대한 이벤트 동작을 요구합니다.

단독으로 쓰이지 않으며, 상속해서 사용하는 클래스입니다.

## 구문
```cpp
class IEditorObject
```

## 메서드

`IEditorObject`에는 다음과 같은 메서드가 있습니다.

| 메서드 | 설명 | 관련 문서 |
| --- | --- | --- |
| `OnInspectorEnter()` | `InspectorTool`에 포커스 상태가 된 직후 1회 호출 | [[IEditorObject] OnInspectorEnter 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BIEditorObject%5D-OnInspectorEnter-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnInspectorStay()` | `InspectorTool`에 포커스 상태일 때 매 틱 호출  | [[IEditorObject] OnInspectorStay 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BIEditorObject%5D-OnInspectorStay-%EB%A9%94%EC%84%9C%EB%93%9C) |
| `OnInspectorExit()` | `InspectorTool`에 포커스 상태가 해제된 직후 1회 호출  | [[IEditorObject] OnInspectorExit 메서드](https://github.com/Scarecrow37/VanishingGround/wiki/%5BIEditorObject%5D-OnDrawInspector-%EB%A9%94%EC%84%9C%EB%93%9C) |

## 설명


## 관련 문서


