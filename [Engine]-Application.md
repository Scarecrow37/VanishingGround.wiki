# Notion Page
[Application(Notion)](https://toothsome-diplodocus-209.notion.site/Application-1c7ce05559d580d0af82cd15fef03144?pvs=4)

# Application

분류: ApplicationCore  
수정: 25-05-25

# 목차

# Application

윈도우 클라이언트를 추상화한 클래스입니다.

윈도우 창의 생성, 엔진의 초기화 및 모듈단위의 클래스 관리, 메시지 펌프를 담당합니다.

# virtual function

### virtual void OnStartupComplete()

애플리케이션의 Initialize 끝난 후 호출되는 함수입니다.

엔진의 준비가 끝난 뒤 가장 처음으로 호출되는 가상함수입니다.

```cpp
void Application::Initialize(HINSTANCE hInstance)
{
    //로케일 설정
    std::setlocale(LC_ALL, ".UTF-8");

    //HINSTANCE 등록
    _hInstance = hInstance;

    //윈도우 생성
    CreateWindowClient();

    //모듈 초기화
    InitModules();

    //기본 메시지 핸들러 등록
    MessageHandler handle(AppMessageHandler, 0);
    AddMessageHandler(handle);

    //게임 모드 체크
    if constexpr (false == Application::IsEditor())
    {
        UmFileSystem.LoadGameDirectory();
    }

    //초기화 완료
    OnStartupComplete();
}
```

### virtual void OnShutdownComplete()

애플리케이션의 UnInitialize 끝난 후 호출되는 함수입니다.

애플리케이션의 Quit 요청 이후 모든 UnInitialize() 과정 이후 마지막으로 호출됩니다.

클라이언트 최종 종료 직전에 호출되는 가상함수입니다.

```cpp
void Application::UnInitialize()
{
    //모듈 해제
    UnInitModules();

    //해제 완료
    OnShutdownComplete();
}
```

# public

## struct MainEntry

윈도우 진입점에서 Application을 실행하기 위한 MainEntry용 static 함수용 구조체 입니다.

윈도우 진입점 외에서는 사용하지 않습니다.

```cpp
int APIENTRY wWinMain(
    _In_ HINSTANCE hInstance,
    _In_opt_ HINSTANCE hPrevInstance,
    _In_ LPWSTR lpCmdLine,
    _In_ int nCmdShow
)
{
    UNREFERENCED_PARAMETER(hPrevInstance);
    UNREFERENCED_PARAMETER(lpCmdLine);

    GameApplication app;
    Application::MainEntry::Initialize(hInstance); //Application을 초기화합니다
    Application::MainEntry::Run();                 //Application루프를 실행합니다.
    Application::MainEntry::UnInitialize();        //Application을 종료합니다.
    return 0;
}
```

## void Quit()

에플리케이션 루프를 종료합니다. 

WM_DESTROY 메시지가 요청되어도 이 함수가 호출됩니다.

## bool IsQuit() const

앱 종료 여부를 반환합니다. 

컴포넌트에서는 OnApplicationQuit 함수를 호출하기 때문에 사용할 필요 없습니다.

주로 모듈들이 필요하면 종료 여부를 확인 할 수 있습니다.

## static constexpr bool IsEditor()

에디터 빌드 여부를 반환해줍니다.

## HINSTANCE GetHInstance() const

현재 실행중인 클라이언트의 HINSTANCE를 반환합니다.

## HWND GetHwnd() const

현재 실행중인 클라이언트의 HWND를 반환합니다.

## void AddMessageHandler(const MessageHandler& handle)

메시지 핸들러를 등록합니다. Application에서 PeekMessage시 핸들러들에게메시지를 전달해줍니다.

메시지 처리가 필요한 모듈들을 위한 함수입니다.

## const SIZE& GetClientSize()

클라이언트 실제 영역을 반환합니다.

# 초기화

엔진을 사용할 클라이언트 프로젝트에서 Application 클래스를 상속받아 클라이언트용 Application 클래스를 만들어야합니다.

이후 생성자에서 protected 맴버들을 통해 윈도우 클라이언트의 스타일, 사이즈, 이름 등 초기 설정을 변경 할 수 있습니다.

또한 AddModule 함수를 통해 모듈을 등록할 수 있습니다.

```cpp
#pragma once
#include "UmFramework.h" //엔진 Framework 해더

//GameApplication 클래스
class GameApplication : public Application
{
public:
    GameApplication();
    virtual ~GameApplication() override;

protected:
    /*모듈 초기화 끝난 후 호출되는 함수*/
    virtual void OnStartupComplete();
    /*모듈 초기화 해제 끝난 후 호출되는 함수*/
    virtual void OnShutdownComplete();
};

GameApplication::GameApplication()
{
    _winClassStyle = CS_HREDRAW | CS_VREDRAW; //윈도우 클래스 스타일
    _winClassName = = L"MyApplicationClass";  //윈도우 클래스 구조체 이름
		
    _windowStyleEX = WS_POPUP;                //윈도우 클라이언트 스타일
    _clientSize = { 1920, 1080 };             //윈도우 클라이언트 실제 영역
    _windowName = L"Umreal Engine";           //윈도우 클라이언트 이름    
    
    if constexpr (Application::IsEditor())
    {
        _editorModule  = AddModule<EditorModule>(); //에디터 모듈 등록
    }
}

GameApplication::~GameApplication()
{

}

void GameApplication::OnStartupComplete() 
{

}

void GameApplication::OnShutdownComplete() 
{

}
```

초기화 과정은 다음과 같습니다.

1. WindowClient 생성
2. 등록된 AppModule 초기화.

생성자에서 설정한 맴버 값을 사용해 윈도우 클라이언트를 생성해 HWND를 생성합니다.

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