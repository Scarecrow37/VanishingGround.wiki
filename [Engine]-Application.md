# Notion Page
[Application(Notion)](https://toothsome-diplodocus-209.notion.site/Application-1c7ce05559d580d0af82cd15fef03144?pvs=4)

# Info
# Application

분류: ApplicationCore

# 목차

# Application

윈도우 클라이언트를 추상화한 클래스입니다.

윈도우 창의 생성, 엔진의 초기화 및 모듈단위의 클래스 관리, 메시지 펌프를 담당합니다.

# 초기화

초기화 과정은 다음과 같습니다.

1. WindowClient 생성
2. 등록된 AppModule 초기화.

HINSTANCE로 윈도우 클라이언트를 생성해 HWND를 설정합니다.

이후 AddModule로 생성된 모듈들의 초기화 함수를 호출합니다.

## IAppModule

엔진 및 클라이언트에서 사용할 모듈들의 추상화 인터페이스입니다.

각 모듈들의 일정한 초기화 호출 순서 및 해제를 제어하기 위해 Application은 IAppModule을 std::vector<std::unique_ptr<IAppModule>>에 동적할당하여 저장합니다.

AddModule 함수는 템플릿 함수로 전달받은 IAppModule을 상속받은 클래스의 인스턴스를 생성가능하도록 하였습니다.

 static_assert를 통해 IAppModule을 상속받은 클래스만 등록이 가능하게 제한하고, std::unorederd_set<std::string>에 해당 typeid(T).name()을 키로 삽입하여 같은 모듈이 여러 번 등록되는 것을 방지 하여 예외처리를 하였습니다.

```cpp
    template <typename T> T* AddModule()
    {
        //모듈 상속받은 클래스만 등록 가능.
        static_assert(std::is_base_of_v<IAppModule, T>, "T is not a module.");

        //중복 모듈 방지
        auto [iter, result] = _moduleSet.insert(typeid(T).name());
        if (!result)
        {
            assert(!"모듈 중복 추가는 불가능 합니다.");
            return nullptr;
        }
        if (_moduleInit)
        {
            assert(!"Application 실행중 모듈 추가는 불가능 합니다.");
            return nullptr;
        }

        _appModuleList.emplace_back(new T);
        return static_cast<T*>(_appModuleList.back().get());
    }
```

필수 모듈들은 Application의 생성자에서, 각 추가적인 모듈은 클라이언트에 Application을 상속받은 클래스에 생성자에서 추가 가능하도록 설계하였습니다.

모듈들은 추가된 순서대로 초기화 함수가 호출되며, 해제는 모듈간 의존성 깨짐 방지를 위해 역순으로 호출됩니다.

## MessageHandler

메시지 펌핑을 해야하는 모듈이나 관리 클래스들을 위한 핸들러 등록 시스템입니다.

MessageHandler 구조체에 처리할 함수를 전달해 AddMessageHandler() 함수로 등록하면 프로시져에서 해당 핸들러들의 함수를 호출해줍니다.

이를 통해 프로시저 다형성을 통해 각 필요한 메시지들을 펌핑할 수 있게 됩니다.

Application의 프로시저는 등록된 MessageHandler들을 순회하면서 함수객체를 통해 함수를 호출해줍니다.

```cpp
LRESULT CALLBACK Application::WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    if (ImGui_ImplWin32_WndProcHandler(hwnd, msg, wParam, lParam))
        return true;

    if (App)
    {
        for (auto& handle : App->_messageHandleList)
        {
            if (handle._handle(hwnd, msg, wParam, lParam))
            {
                return true;
            }
        }
    }

    switch (msg)
    {
    case WM_DESTROY:
        PostQuitMessage(0);
        return true;
    }

    return DefWindowProc(hwnd, msg, wParam, lParam);
}
```

# 루프

기본 에플리케이션 루프는 다음과 같습니다.

![](https://raw.githubusercontent.com/Scarecrow37/VanishingGround/refs/heads/main/Diagram/GameEngineFlowChart.drawio.svg)

## PeekMessage

한 프레임 사이클 안에 발생한 모든 메시지들을 전부 처리 한 뒤 게임 사이클을 실행하도록 하여 메시지 반응이 바로 이루어지도록 합니다.

## TimeSystem Update

델타 타임을 갱신합니다.

QueryPerformanceCounter() 함수를 이용해 정확한 Tick 타임을 측정합니다.

## EditorModule Update

에디터 루프를 실행합니다.

컴파일 타임 조건문 if constexpr을 활용해 해당 코드는 에디터 빌드에서만 작동되도록 처리했습니다.

## Animation Update

Renderer의 애니메이션 업데이트를 실행합니다.

게임 씬 Life Cycle 이전에 반드시 호출되어야 애니메이션 값이 적용된 행렬을 추가로 변환 할 수 있습니다.

## SceneManager Update

게임 씬 루프를 실행합니다.

오브젝트, 컴포넌트들의 Life Cycle이 실행됩니다.

## Rendering

화면에 그려질 객체들을 업데이트 및 Draw 합니다.

실질적인 DX12 렌더링 파이프라인이 실행됩니다.