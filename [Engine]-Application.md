# Notion Page
[Application(Notion)](https://toothsome-diplodocus-209.notion.site/Application-1c7ce05559d580d0af82cd15fef03144?pvs=4)

# Application

분류: ApplicationCore  
최종 편집 일시: 2025년 8월 11일 오후 3:35

# 1. API 설명 (사용법)

## 개요

`Application` 클래스는 윈도우 애플리케이션의 전체 생명주기를 관리하는 핵심 클래스입니다. 싱글턴 패턴으로 구현되어 있으며(`App` 포인터), 프로젝트의 메인 진입점(`MainEntry`)을 통해 엔진의 초기화, 메인 루프 실행, 리소스 정리 및 종료를 담당합니다.

이 클래스를 사용하는 프로젝트는 `Application`을 직접 생성하는 대신, `Application::MainEntry`의 static 함수들을 `WinMain`에서 호출해야 합니다.

## 주요 공개 API

### 정적 멤버 및 구조체

- **`static constexpr bool IsEditor()`**
    - 현재 빌드가 에디터 모드인지 여부를 컴파일 타임에 반환합니다.
- **`struct Application::MainEntry`**
    - 애플리케이션의 메인 진입점을 제공하는 중첩 구조체입니다.
    - `static void Initialize(HINSTANCE hInstance)`: 애플리케이션과 모든 모듈을 초기화합니다. `WinMain`의 시작 부분에서 호출해야 합니다.
    - `static void Run()`: 애플리케이션의 메인 루프를 시작합니다. 메시지 처리, 게임 로직 업데이트, 렌더링이 수행됩니다.
    - `static void UnInitialize()`: 애플리케이션 종료 시 모든 리소스를 정리합니다.

### 멤버 함수

- **`void Quit()`**
    - 애플리케이션의 메인 루프를 종료하도록 `_isQuit` 플래그를 설정합니다.
- **`bool IsQuit() const`**
    - 애플리케이션이 종료 상태인지 여부를 반환합니다.
- **`HINSTANCE GetHInstance() const`**
    - 애플리케이션의 인스턴스 핸들(`HINSTANCE`)을 반환합니다.
- **`HWND GetHwnd() const`**
    - 메인 윈도우 핸들(`HWND`)을 반환합니다.
- **`void AddMessageHandler(const MessageHandler& handle)`**
    - 사용자 정의 Windows 메시지 핸들러를 등록합니다. 등록된 핸들러는 우선순위(`messageOrder`)에 따라 정렬되어 메시지를 처리합니다.
- **`const SIZE& GetClientSize()`**
    - 윈도우의 클라이언트 영역 크기를 반환합니다.

### 사용 예시 (WinMain)

```cpp
int APIENTRY wWinMain(_In_ HINSTANCE hInstance,
                     _In_opt_ HINSTANCE hPrevInstance,
                     _In_ LPWSTR    lpCmdLine,
                     _In_ int       nCmdShow)
{
    // 사용자 정의 Application 클래스 생성
    MyGameApplication app;

    // 애플리케이션 초기화
    Application::MainEntry::Initialize(hInstance);

    // 메인 루프 실행
    Application::MainEntry::Run();

    // 애플리케이션 종료 및 정리
    Application::MainEntry::UnInitialize();

    return 0;
}

```

## virtual function

### virtual void OnStartupComplete()

애플리케이션의 Initialize 끝난 후 호출되는 함수입니다.

엔진의 준비가 끝난 뒤 가장 처음으로 호출되는 가상함수입니다.

### virtual void OnShutdownComplete()

애플리케이션의 UnInitialize 끝난 후 호출되는 함수입니다.

애플리케이션의 Quit 요청 이후 모든 UnInitialize() 과정 이후 마지막으로 호출됩니다.

클라이언트 최종 종료 직전에 호출되는 가상함수입니다.

## 초기화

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

---

# 2. 내부 구현 설명

## 루프

기본 에플리케이션 루프는 다음과 같습니다.

![](https://raw.githubusercontent.com/Scarecrow37/VanishingGround/refs/heads/main/Diagram/GameEngineFlowChart.drawio.svg)

## 주요 멤버 변수

- `static Application* App`: 싱글턴 인스턴스를 가리키는 정적 포인터.
- `bool _isQuit`: 메인 루프의 종료 여부를 제어하는 플래그.
- `HWND _hWnd`: 메인 윈도우의 핸들.
- `HINSTANCE _hInstance`: 애플리케이션의 인스턴스 핸들.
- `MSG _msg`: Windows 메시지를 저장하는 구조체.
- `vector<unique_ptr<IAppModule>> _appModuleList`: `AddModule`을 통해 등록된 모든 애플리케이션 모듈들을 소유하고 관리하는 벡터.
- `vector<MessageHandler> _messageHandleList`: 등록된 메시지 핸들러 목록.
- `LPCWSTR _winClassName`, `_windowName` 등: 윈도우 생성에 사용되는 속성들. `Initialize` 전에 자식 클래스에서 커스터마이징할 수 있습니다.

## 메서드 구현 상세

- **`WndProc`**
    - Windows 메시지를 처리하는 정적 콜백 함수입니다.
    
    ```cpp
    LRESULT CALLBACK Application::WndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
    {
        // 1. ImGui가 메시지를 우선 처리하도록 전달
        if (ImGui_ImplWin32_WndProcHandler(hwnd, msg, wParam, lParam))
            return true;
    
        // 2. Application에 등록된 커스텀 핸들러들에게 메시지 전달
        if (App)
        {
            for (auto& handle : App->_messageHandleList)
            {
                if (handle._handle(hwnd, msg, wParam, lParam))
                {
                    return true; // 핸들러가 메시지를 처리했으면 true 반환
                }
            }
        }
    
        // 3. 기본적인 메시지 처리 (예: 창 종료)
        switch (msg)
        {
        case WM_DESTROY:
            PostQuitMessage(0); // WM_QUIT 메시지를 보내 메인 루프 종료 유도
            return true;
        }
    
        // 4. 위에서 처리되지 않은 메시지는 기본 핸들러로 전달
        return DefWindowProc(hwnd, msg, wParam, lParam);
    }
    
    ```
    
- **`Application` (생성자)**
    - 싱글턴 인스턴스를 설정하고 필수 모듈들을 등록합니다.
    
    ```cpp
    Application::Application()
    {
        // Application은 하나만 존재해야 함 (싱글턴)
        if (App)
        {
            assert(!"Application은 하나만 존재 가능합니다.");
            _isQuit = true;
            return;
        }
        App = this;
    
        // 엔진 작동에 필수적인 모듈들을 등록
        AddModule<EngineCoresModule>();
        _imguiDX12Module = AddModule<ImGuiDX12Module>();
        _filesystemModule = AddModule<FileSystemModule>();
        _audioModule      = AddModule<AudioModule>();
        AddModule<GraphicsModule>();
    }
    
    ```
    
- **`Initialize`**
    - 윈도우 생성, COM 초기화, 모듈 초기화 등 애플리케이션 시작에 필요한 작업을 수행합니다.
    
    ```cpp
    void Application::Initialize(HINSTANCE hInstance)
    {
        // 로케일 설정
        std::setlocale(LC_ALL, ".UTF-8");
    
        // 인스턴스 핸들 저장
        _hInstance = hInstance;
    
        // 윈도우 생성
        CreateWindowClient();
    
        // COM 라이브러리 초기화
        HRESULT hr = CoInitializeEx(NULL, COINIT_MULTITHREADED);
        if (FAILED(hr))
        {
            __debugbreak();
        }
    
        // 등록된 모든 모듈 초기화
        InitModules();
    
        // 기본 메시지 핸들러 등록 (WM_SIZE 등 처리)
        MessageHandler handle(AppMessageHandler, 0);
        AddMessageHandler(handle);
    
        // 게임 모드일 경우 게임 데이터 로드
        if constexpr (false == Application::IsEditor())
        {
            UmFileSystem.LoadGameDirectory();
        }
    
        // 팩토리 초기화
        UmFactoryRegister.InvokeRegister();
    
        // 자식 클래스에서 추가 초기화할 수 있도록 가상 함수 호출
        OnStartupComplete();
    }
    
    ```
    
- **`Run`**
    - 애플리케이션의 메인 루프를 실행하며, 메시지 처리와 게임/엔진 업데이트 및 렌더링을 반복합니다.
    
    ```cpp
    void Application::Run()
    {
        // _isQuit 플래그가 true가 될 때까지 계속 반복
        while (!_isQuit)
        {
            // 처리할 Windows 메시지가 있는지 확인
            if (PeekMessage(&_msg, NULL, 0, 0, PM_REMOVE))
            {
                // WM_QUIT 메시지인 경우, 루프를 안전하게 종료
                if (_msg.message == WM_QUIT)
                {
                    Quit();
                    break;
                }
                // 메시지를 변환하고 WndProc에서 처리하도록 전달
                TranslateMessage(&_msg);
                DispatchMessage(&_msg);
            }
            else
            {
                // 처리할 메시지가 없으면 엔진의 한 프레임을 실행
                // 1. 시간 업데이트 (DeltaTime 계산)
                ETimeSystem::Engine::TimeSystemUpdate();
                float deltaTime = engineCore->Time.DeltaTime();
    
                // 2. ImGui 새 프레임 시작
                _imguiDX12Module->ImguiBegin();
    
                // 3. 에디터 관련 업데이트 (에디터 모드일 경우)
                if constexpr (true == Application::IsEditor())
                {
                    _filesystemModule->Update();
                    Global::editorModule->Update();
                }
    
                // 4. 각종 업데이트 및 렌더링 순차 호출
                Global::engineCore->Graphics.UpdateAnimation(deltaTime);
                ESceneManager::Engine::SceneUpdate();
                Global::engineCore->Graphics.Update(deltaTime);
                Global::engineCore->Graphics.Render();
                _imguiDX12Module->ImguiEnd();
    
                // 5. 씬 최종 업데이트
                ESceneManager::Engine::SceneFinalUpdate();
    
                // 6. 최종 결과물을 화면에 표시 (버퍼 플립)
                Global::engineCore->Graphics.Flip();
            }
        }
    }
    
    ```
    
- **`UnInitialize`**
    - 애플리케이션 종료 시 호출되어 모든 리소스를 정리합니다.
    
    ```cpp
    void Application::UnInitialize()
    {
        // 등록된 모듈들을 등록의 역순으로 정리
        UnInitModules();
    
        // COM 라이브러리 해제
        CoUninitialize();
    
        // 자식 클래스에서 추가 정리할 수 있도록 가상 함수 호출
        OnShutdownComplete();
    }
    
    ```
    

# 3. 편집 기록

## 25-05-25

- 편집 기록 추가
- 가상 함수 설명 추가
- public 함수 및 MainEntry 구조체 설명 추가
- 초기화 파트에 상속 설명 및 생성자 예제 추가

## 25-08-11

- 문서 가독성 개선 및 내부 구현 설명 추가