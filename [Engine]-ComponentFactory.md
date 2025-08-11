# Notion Page
[ComponentFactory (Notion)](https://toothsome-diplodocus-209.notion.site/ComponentFactory-1c1ce05559d580e7b342e80311087239?pvs=4)

# ComponentFactory

분류: EngineCore  
최종 편집 일시: 2025년 8월 11일 오후 4:56

# 1. 개요

`EComponentFactory`는 컴포넌트를 생성하고 관리하는 핵심 클래스입니다. 주요 역할은 다음과 같습니다.

1. **DLL 기반 컴포넌트 관리**: 게임 로직이 담긴 `GameScripts.dll`을 동적으로 로드하고, 필요시 리로드(Re-build)합니다.
2. **동적 컴포넌트 생성**: `typeid().name()`으로 얻은 클래스 이름(문자열)을 기반으로 해당 컴포넌트의 인스턴스를 동적으로 생성합니다.
3. **직렬화/역직렬화**: 컴포넌트의 데이터를 `YAML` 형식으로 변환하거나, `YAML` 노드로부터 컴포넌트의 데이터를 복원합니다.
4. **엔진-스크립트 연결**: 엔진에 내장된 컴포넌트와 DLL에 포함된 스크립트 컴포넌트를 모두 동일한 방식으로 생성하고 관리할 수 있는 인터페이스를 제공합니다.

# 2. 주요 API 및 사용법

- **`bool InitalizeComponentFactory()`**
    - 스크립트 DLL을 빌드하고 로드하여 팩토리를 초기화합니다. 에디터에서는 플레이 모드가 아닐 때만 호출 가능하며, 이미 로드된 DLL이 있다면 리로드합니다.
- **`void UninitalizeComponentFactory()`**
    - 로드된 스크립트 DLL을 언로드하고 모든 컴포넌트 인스턴스를 파괴합니다.
- **`Component* AddComponentToObject(GameObject* ownerObject, std::string_view typeid_name)`**
    - `typeid().name()`으로 전달받은 클래스 이름에 해당하는 컴포넌트를 생성하여 `ownerObject`에 부착합니다. 생성된 컴포넌트는 씬의 생명주기에 등록됩니다.
- **`const std::vector<std::string>& GetNewComponentKeyList()`**
    - 현재 로드된 DLL에서 생성 가능한 모든 컴포넌트의 클래스 이름 목록을 반환합니다. (에디터의 'Add Component' 메뉴 등에 사용)
- **`void MakeScriptFile(const char* fileName) const`**
    - 새로운 컴포넌트 스크립트 파일(.h, .cpp)의 템플릿을 생성합니다.
- **`YAML::Node SerializeToYaml(Component* component)`**
    - 컴포넌트의 상태(리플렉션으로 노출된 필드)를 YAML 노드로 직렬화하여 반환합니다.
- **`Component* AddComponentToYamlLifeCycle(GameObject* ownerObject, YAML::Node* componentNode)`**
    - YAML 노드로부터 컴포넌트를 생성하고 데이터를 복원하여 `ownerObject`에 부착합니다. 생성된 컴포넌트는 씬의 생명주기에 등록됩니다.

# 3. 내부 구현 상세

## DLL 관리 및 함수 분석

`ComponentFactory`는 `GameScripts.dll`을 동적으로 로드하여 컴포넌트를 관리합니다. 이를 위해 DLL 파일의 PE(Portable Executable) 헤더를 직접 분석하여 `export`된 함수 목록을 추출하는 과정을 거칩니다.

### PE(Portable Executable) 헤더 분석

PE는 Windows 실행 파일 형식으로, DLL도 이에 해당합니다. PE 파일은 내부에 메타데이터를 담은 PE 헤더를 가지고 있으며, 이 헤더를 파싱하면 DLL이 `export`하는 함수들의 이름을 알아낼 수 있습니다.

PE 헤더 구조에서 필요한 정보는 Export Table(`.edata`)에 있으며, 여기에 접근하는 과정은 다음과 같습니다.

1. **DOS & NT 헤더 접근**: DLL 모듈 핸들(`HMODULE`)의 시작 주소로부터 `IMAGE_DOS_HEADER`를 얻고, 여기서 `e_lfanew` 오프셋을 이용해 `IMAGE_NT_HEADERS`의 위치를 찾습니다.
    
    ```cpp
    PIMAGE_DOS_HEADER dosHeader = (PIMAGE_DOS_HEADER)dllModule;
    PIMAGE_NT_HEADERS ntHeaders = (PIMAGE_NT_HEADERS)((BYTE*)dllModule + dosHeader->e_lfanew);
    
    ```
    
2. **Export Table RVA 획득**: `IMAGE_NT_HEADERS`에서 Export Table의 RVA(Relative Virtual Address, 기준 주소로부터의 상대 주소)를 얻습니다.
    
    ```cpp
    DWORD exportDirectoryRVA = ntHeaders->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT].VirtualAddress;
    
    ```
    
3. **Export Table 접근**: 모듈 시작 주소에 RVA를 더해 Export Table(`IMAGE_EXPORT_DIRECTORY`)의 실제 주소를 계산합니다.
    
    ```cpp
    PIMAGE_EXPORT_DIRECTORY exportDirectory = (PIMAGE_EXPORT_DIRECTORY)((BYTE*)dllModule + exportDirectoryRVA);
    
    ```
    
4. **함수 이름 목록 파싱**: Export Table의 `AddressOfNames` 멤버는 `export`된 함수 이름들의 RVA 배열을 가리킵니다. 이 배열을 순회하며 각 함수의 이름을 문자열로 읽어옵니다.
    
    ```cpp
    DWORD* namesRVA = (DWORD*)((BYTE*)dllModule + exportDirectory->AddressOfNames);
    for (DWORD i = 0; i < exportDirectory->NumberOfNames; i++)
    {
        const char* functionName = (const char*)((BYTE*)dllModule + namesRVA[i]);
        // ... 함수 이름을 벡터에 저장 ...
    }
    
    ```
    

### GetDLLFuntionNameList() 구현

위 과정을 구현한 `dllUtility::GetDLLFuntionNameList` 함수는 `HMODULE`을 인자로 받아 `export`된 모든 함수의 이름을 `std::vector<std::string>`으로 반환합니다. 팩토리는 이 목록을 받아 컴포넌트 생성에 사용합니다.

```cpp
std::vector<std::string> dllUtility::GetDLLFuntionNameList(HMODULE dllModule)
{
    std::vector<std::string> out;

    if (!dllModule) return out;

    PIMAGE_DOS_HEADER dosHeader = (PIMAGE_DOS_HEADER)dllModule;
    if (dosHeader->e_magic != IMAGE_DOS_SIGNATURE) return out;

    PIMAGE_NT_HEADERS ntHeaders = (PIMAGE_NT_HEADERS)((BYTE*)dllModule + dosHeader->e_lfanew);
    if (ntHeaders->Signature != IMAGE_NT_SIGNATURE) return out;

    DWORD exportDirectoryRVA = ntHeaders->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT].VirtualAddress;
    if (!exportDirectoryRVA) return out;

    PIMAGE_EXPORT_DIRECTORY exportDirectory = (PIMAGE_EXPORT_DIRECTORY)((BYTE*)dllModule + exportDirectoryRVA);

    DWORD* namesRVA = (DWORD*)((BYTE*)dllModule + exportDirectory->AddressOfNames);
    if (!namesRVA) return out;

    for (DWORD i = 0; i < exportDirectory->NumberOfNames; i++)
    {
        const char* functionName = (const char*)((BYTE*)dllModule + namesRVA[i]);
        if (!IsBadReadPtr(functionName, 1))
        {
            out.push_back(functionName);
        }
    }
    return out;
}

```

## 컴포넌트 생성 방식

### DLL Export 규칙

`ComponentFactory`는 DLL로부터 `New`라는 접두사를 가진 함수들을 컴포넌트 생성자로 인식합니다. DLL 프로젝트에서는 이 규칙에 맞춰 컴포넌트 생성 함수를 `export`해야 합니다.

- DLL의 `export` 함수는 `new` 키워드로 컴포넌트를 동적 할당한 후, 부모인 `Component*` 포인터로 업캐스팅하여 반환합니다.
- 이 과정은 매크로를 통해 자동화되어 있어, 개발자는 쉽게 새로운 컴포넌트 타입을 추가하고 `export`할 수 있습니다.

### 엔진 코어 참조 문제 해결

EXE와 DLL은 서로 다른 메모리 영역을 사용하므로, EXE의 전역 변수(예: 싱글턴 엔진 시스템)를 DLL에서 직접 참조할 수 없습니다. 이 문제를 해결하기 위해 다음과 같은 아키텍처를 사용합니다.

1. DLL은 `InitalizeUmrealScript`와 같은 초기화 함수를 `export`합니다.
2. EXE(팩토리)는 DLL 로드 후 이 초기화 함수를 호출하면서, 엔진의 핵심 기능에 접근할 수 있는 `EngineCores` 객체의 포인터를 인자로 전달합니다.
3. DLL은 전달받은 이 포인터를 내부에 저장하고, 엔진 시스템에 접근할 때마다 이 포인터를 통해 EXE와 동일한 인스턴스를 사용합니다.

## 주요 메서드 구현

- **`InitalizeComponentFactory`**
    - 팩토리의 핵심 로직으로, DLL 빌드, 기존 컴포넌트 상태 백업, DLL 언로드, 새 DLL 로드, 함수 포인터 매핑, 컴포넌트 복원 순서로 진행됩니다.
    
    ```cpp
    bool EComponentFactory::InitalizeComponentFactory()
    {
        // ... (에디터 플레이 모드 체크, 배치 파일 실행) ...
    
        // 1. 기존 컴포넌트 상태 백업
        static std::vector<std::tuple<GameObject*, std::string, int, std::string>> addList;
        // ... (기존 컴포넌트 순회하며 정보 백업) ...
    
        // 2. 기존 DLL 언로드
        FreeLibrary(m_scriptsDll);
        m_scriptsDll = NULL;
    
        // 3. 새 DLL 로드
        m_scriptsDll = LoadLibraryW(L"GameScripts.dll");
    
        // 4. DLL에서 함수 포인터 가져오기 (GetDLLFuntionNameList 사용)
        std::vector<std::string> funcList = dllUtility::GetDLLFuntionNameList(m_scriptsDll);
        // ... GetProcAddress로 초기화 함수 포인터 획득 및 호출 ...
    
        // 5. 모든 컴포넌트 생성자 함수 포인터를 맵에 등록
        for (/* ... funcList 순회 ... */)
        {
            if (funcName.find("New") != std::string::npos) // 이름에 "New"가 포함된 함수를 생성자로 간주
            {
                // ... GetProcAddress로 생성자 함수 포인터 획득 및 맵에 등록 ...
            }
        }
    
        // 6. 백업된 컴포넌트들 다시 생성 및 복원
        for (auto& [gameObject, key, index, reflectData] : addList)
        {
            // ... NewComponent로 생성 및 데이터 복원 ...
        }
        return true;
    }
    
    ```
    
- **`NewComponent`**
    - `typeid().name()` 문자열을 키로 사용하여 `_newScriptsFunctionMap`에서 생성자 함수를 찾아 컴포넌트를 생성합니다.
    
    ```cpp
    std::shared_ptr<Component> EComponentFactory::NewComponent(std::string_view typeid_name)
    {
        std::shared_ptr<Component> newComponent;
        // 1. 맵에서 클래스 이름으로 생성 함수를 검색
        auto findIter = _newScriptsFunctionMap.find(typeid_name.data());
        if (findIter != _newScriptsFunctionMap.end())
        {
            auto& [name, func] = *findIter;
            // 2. 함수 포인터를 호출하여 컴포넌트 인스턴스 생성
            newComponent.reset(func());
            // 3. 추적을 위해 인스턴스 목록에 weak_ptr 추가
            _componentInstanceVec.emplace_back(name, newComponent);
        }
        return newComponent;
    }
    
    ```
    

# 편집 기록

### 25-05-26

- 편집 기록 항목 추가
- public 함수 설명 추가

### 25-08-11

- 문서 가독성 개선