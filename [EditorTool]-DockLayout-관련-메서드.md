[[Notion Link]](https://absorbing-sole-136.notion.site/EditorTool-DockLayout-1d6c4d13182980409207f10764151e81)

# EditorTool::SetDockLayout 메서드


## 구문

```cpp
void SetDockLayout([`DockLayout`](https://www.notion.so/Editor-DockLayout-1d6c4d131829800db201cc52eef6cc9a?pvs=21) layout);
```


## 매개변수

[`DockLayout`](https://www.notion.so/Editor-DockLayout-1d6c4d131829800db201cc52eef6cc9a?pvs=21) layout

: 도킹 레이아웃의 영역입니다.


## 반환 값

해당 메서드는 반환 값이 없습니다.


## 설명

`SetDockLayout`는 해당 Gui의 초기 도킹 레이아웃 영역을 지정합니다.

해당 함수는 첫 `OnStartGui`함수가 호출되기 전에 호출해야 정상적으로 작동합니다. `OnStartGui`함수가 호출된 후 지정할 시, 값은 바뀌지만 레이아웃이 적용되지 않은 상태로 출력합니다.

이미 프로그램을 한 번 이상 실행하여 ini파일이 저장이 된 상태라면, 해당 함수의 호출이 의미가 없습니다.

## 사용 예시

- 아래는 여러 EditorTool을 상속한 객체를 초기화해 초기 도킹 레이아웃을 지정하는 예시입니다.
    
    ```cpp
    EditorHierarchyTool::EditorHierarchyTool()
    {
        SetLabel("HierarchyView");
        SetInitialDockLayout(DockLayout::LEFT);
    }
    
    EditorInspectorTool::EditorInspectorTool()
    {
        SetLabel("InspectorView");
        SetInitialDockLayout(DockLayout::RIGHT);
    }
    
    EditorSceneTool::EditorSceneTool()
    {
        SetLabel("SceneView");
        SetInitialDockLayout(DockLayout::UP);
    }
    
    EditorAssetBrowserTool::EditorAssetBrowserTool()
    {
        SetLabel("AssetBrowser");
        SetInitialDockLayout(DockLayout::DOWN);
    }
    
    EditorDebugTool::EditorDebugTool()
    {
        SetLabel("Debug");
        SetDockLayout(DockLayout::DOWN);
    }
    ```
    ![](https://absorbing-sole-136.notion.site/image/attachment%3Ae033b1a4-332c-4cb2-bbff-01258808049d%3Aimage.png?table=block&id=1d6c4d13-1829-802f-b43b-fb4ad7ff801c&spaceId=77704db0-765d-4d32-9a39-c151d8eef7e1&width=1360&userId=&cache=v2)

***


# EditorTool::GetDockLayout 메서드

## 구문

```cpp
DockLayout GetDockLayout();
```

## 매개변수

해당 메서드는 매개변수가 없습니다.


## 반환 값

[`DockLayout`](https://www.notion.so/Editor-DockLayout-1d6c4d131829800db201cc52eef6cc9a?pvs=21) 

: 해당 객체의 도킹 레이아웃 영역입니다.


## 설명

`GetDockLayout`는 `SetDockLayout`으로 설정한 도킹 레이아웃 영역을 가져옵니다.

에디터에서 임의로 도킹 영역을 설정해도 반환 값은 `SetDockLayout`에서 설정한 값을 반환하니 주의해야합니다.


## 사용 예시

***

# 관련 문서

[[Editor] EditorTool 클래스](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-EditorTool-%ED%81%B4%EB%9E%98%EC%8A%A4)

[[Editor] DockLayout 구조체](https://github.com/Scarecrow37/VanishingGround/wiki/%5BEditor%5D-DockLayout-%EA%B5%AC%EC%A1%B0%EC%B2%B4)