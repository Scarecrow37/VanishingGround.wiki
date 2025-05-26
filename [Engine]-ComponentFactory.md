# Notion Page
[ComponentFactory (Notion)](https://toothsome-diplodocus-209.notion.site/ComponentFactory-1c1ce05559d580e7b342e80311087239?pvs=4)

# ComponentFactory

분류: EngineCore  
수정: 25-05-26

# 목차

# ComponentFactory

DLL로 분리된 컴포넌트의 DLL 로드 및 컴포넌트의 생성을 관리합니다.

컴포넌트가 작성된 개별적인  DLL프로젝트를 빌드하고, 클라이언트에 로드해줍니다.

생성된 컴포넌트가 존재하면 모두 회수한뒤, 새로 로드한 DLL의 컴포넌트로 다시 동적할당해 전달해줍니다.

에디터 및 엔진용 코드들을 위한 시스템 객체입니다.

# public

## bool InitalizeComponentFactory()

컴포넌트 팩토리를 초기화합니다. 에디터 모드와 일반 게임 빌드에서의 작동이 다릅니다.

성공하면 TRUE 실패시 FALSE를 반환합니다.

- 에디터
    1. 게임 스크립트 DLL을 빌드합니다.
    2. DLL을 로드합니다.
    3. DLL 헤더를 파싱해서 컴포넌트 생성하는 함수들을 전부 등록합니다.
- 게임
    1. 게임 스크립트 DLL을 로드합니다.
    2. DLL 헤더를 파싱해서 컴포넌트 생성하는 함수들을 전부 등록합니다.

## void UninitalizeComponentFactory()

생성된 모든 컴포넌트들을 destroy 한 뒤, 게임 스크립트 DLL을 언로드합니다.

EngineCores가 Uninitalize 될때 자동으로 호출됩니다.

## Component* AddComponentToObject(GameObject* ownerObject, std::string_view typeid_name)

 Component* AddComponentToObject(GameObject* ownerObject, std::string_view typeid_name)

특정 오브젝트에 컴포넌트를 추가합니다.

템플릿으로 램핑한 GameObject의 AddComponent 맴버함수를 위한 함수입니다.

- 매개변수
    - ownerObject : 컴포넌트를 추가할 오브젝트 대상입니다.
    - typeid_name : 추가할 컴포넌트의 typeid().name() 입니다. 키로 사용됩니다.

## const std::vectorstd::string& GetNewComponentKeyList()

스크립트 DLL의 모든 컴포넌트 생성 키들을 반환합니다.

## bool HasComponent(std::string_view typeid_name)

해당 키를 가지는 컴포넌트의 존재 유무를 확인합니다.

- 매개변수
    - typeid_name : 컴포넌트의 typeid().name()

## void MakeScriptFile(const char* fileName) const

새로운 컴포넌트 클래스의 h, cpp 파일을 생성합니다.
파일 이름과 같은 컴포넌트 클래스를 정의해줍니다. 

- 매개변수
    - fileName : 클래스 이름 (파일 이름)

## YAML::Node SerializeToYaml(Component* component)

컴포넌트를 YAML::Node 객체로 직렬화해서 반환합니다.

- 매개변수
    - component : 직렬화할 컴포넌트의 포인터

## bool AddComponentToYamlLifeCycle(GameObject* ownerObject, YAML::Node* componentNode)

bool AddComponentToYamlLifeCycle(GameObject* ownerObject, YAML::Node* componentNode)

YAML::Node 형식으로 직렬화된 컴포넌트를 오브젝트에 추가 한 뒤, 라이프 사이클에 포함시킵니다.

## bool AddComponentToYamlNow(GameObject* ownerObject, YAML::Node* componentNode);

 bool AddComponentToYamlNow(GameObject* ownerObject, YAML::Node* componentNode)

컴포넌트를 오브젝트에 즉시 추가합니다. 씬 라이프사이클에는 추가하지 않습니다.

기존 함수는 라이프 사이클에 의해 특정 타이밍에 추가되지만, 

이 함수는 프리팹 리소스용으로 추가하는 함수이기 때문에 오브젝트에 바로 추가됩니다.

주의 : Component의 라이프 사이클 함수에서 호출하면 프로그램이 비정상 종료됩니다.

## void InsertComponentToObject(GameObject* object, std::shared_ptr<Component>& component, int index)

void InsertComponentToObject(GameObject* object, std::shared_ptr<Component>& component, int index)

컴포넌트를 원하는 인덱스에 삽입합니다.

에디터용 Command를 위한 함수입니다.

# DLL의 Export된 함수 분석

컴포넌트 팩토리는 dll를 로드한 뒤, 해당 dll의 PE 헤더를 분석해 export된 모든 함수의 이름을 분석합니다.

## **PE(Portable Executable)**

PE는 윈도우의 실행파일 형식을 말하며 다음과 같은 종류들이 있습니다.

1. **실행 계열 : EXE, SCR**
2. **라이브러리 계열 : DLL, OCX, CPL, DRV**
3. **드라이버 계열 : SYS, VXD**
4. **오브젝트 파일 계열 : OBJ**

PE는 실행파일을 위한 메타데이터인 PE헤더가 존재하며, 이를 파싱하면 DLL의 export된 함수의 이름들을 문자열로 가져올 수 있습니다.

PE 헤더의 구조는 다음과 같습니다.

![image](https://github.com/user-attachments/assets/37f3c2eb-2da2-43ee-b23c-53173ff97694)

여기서 필요한건 Export Table이며, **PE 헤더를 통해 Export Table의 위치를 찾아야 합니다.**

```cpp
PIMAGE_DOS_HEADER dosHeader = (PIMAGE_DOS_HEADER)dllModule;
PIMAGE_NT_HEADERS ntHeaders = (PIMAGE_NT_HEADERS)((BYTE*)dllModule + dosHeader->e_lfanew);
```

PE해더는 해당 HMODULE의 가장 앞부분에 존재하기 때문에 PIMAGE_DOS_HEADER 타입으로 캐스팅 가능합니다. 

이후 e_lfanew값을 이용해서 IMAGE_NT_HEADERS가 존재하는 오프셋을 찾아 포인터를 이동해 PIMAGE_NT_HEADERS로 캐스팅해서 PIMAGE_NT_HEADERS를 가져옵니다.

```cpp
DWORD exportDirectoryRVA = ntHeaders->OptionalHeader.DataDirectory[IMAGE_DIRECTORY_ENTRY_EXPORT].VirtualAddress;
```

이제 **Export Table의 RVA(Relative Virtual Address)를 찾아 알아낼수 있습니다.**

RVA를 HMODULE 시작 주소에 더하면 **Export Table에 접근 가능하게 됩니다.**

```cpp
PIMAGE_EXPORT_DIRECTORY exportDirectory = (PIMAGE_EXPORT_DIRECTORY)((BYTE*)dllModule + exportDirectoryRVA);
```

Export Table RVA를 통해 PIMAGE_EXPORT_DIRECTORY에 접근합니다.

Export Table에는 AddressOfNames라는 맴버로 dll의 export된 함수 이름들에 대한 RVA 배열을 얻을 수 있습니다. 

```cpp
DWORD* namesRVA = (DWORD*)((BYTE*)dllModule + exportDirectory->AddressOfNames);
```

이렇게 해당 함수 이름들의 RVA를 가지고 있는 배열을 얻고, HMODULE에서 해당 RVA를 통해 접근하면 함수 이름들을 전부 파싱할 수 있게 됩니다.

Export Table에는 NumberOfNames라는 맴버로 이름의 개수도 확인 가능하기 때문에 for문으로 파싱 가능합니다.

```cpp
for (DWORD i = 0; i < exportDirectory->NumberOfNames; i++) 
{
    const char* functionName = (const char*)((BYTE*)dllModule + namesRVA[i]); 
    if (!IsBadReadPtr(functionName, 1)) 
    {
        out.push_back(functionName);
    }
}
```

## GetDLLFuntionNameList()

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
    if (!namesRVA)
    {
        return out;
    }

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

이를 통해 DLL의 모든 함수의 이름을 std::vector<std::string> 타입으로 반환하고, 컴포넌트 팩토리는 해당 함수들을 key - value로 매칭시켜 DLL의 컴포넌트 생성을 책임질 수 있게 됩니다.

# 컴포넌트 생성하기

ComponentFactory는 DLL 프로젝트의 네이밍 규칙에 의해 함수 이름을 파싱하여 컴포넌트의 typeid().name()을 키로 사용하고 DLL 함수의 포인터를 value로 매칭시켜 저장합니다.

또한 별도로 std::vector에도 key 값들만 저장을해 빠른 key 순회를 가능하도록 했습니다. 

## DLL export 규칙

DLL 프로젝트와 클라이언트 프로젝트는 모두 동일한 게임 엔진 프레임워크의 정적 라이브러리를 참조하며, 컴포넌트는 해당 프레임워크의 컴포넌트 베이스 클래스를 상속받아 사용합니다.

DLL에서는 `export` 함수를 통해, 오버라이딩된 컴포넌트를 `new`로 동적 할당한 후, `Component` 포인터로 업캐스팅하여 반환하는 함수를 정의합니다.

이를 자동화하기 위해, 해당 함수를 정의하는 매크로 함수를 `define`하고, 이러한 함수들을 포함하는 헤더 파일을 생성하는 기능도 `export`합니다. 이후, 이 함수를 호출하면 기본적인 파생 컴포넌트 클래스 추가 및 `export` 함수 정의가 자동으로 이루어져, 다양한 파생 컴포넌트를 쉽게 제작할 수 있도록 합니다.

## DLL의 클라이언트 엔진 코어를 참조하기

정적 라이브러리에서 제공하는 기능 중 싱글톤 객체를 단순한 전역 변수나 `static` 변수로 사용하면, DLL에서 해당 싱글톤 객체에 접근할 때 DLL의 메모리 영역에 별도로 생성되는 문제가 발생합니다.

이를 해결하기 위해, DLL에 `Init` 함수를 정의하고, 클라이언트의 엔진 코어들을 참조형으로 묶어 구조체로 전달합니다. DLL에서 이 구조체를 동적으로 할당하여 접근하면, DLL에서도 EXE 메모리에 로드된 동일한 엔진 코어에 접근할 수 있어, 일관된 엔진 코어 시스템을 사용할 수 있게 됩니다.

DLL 프로젝트와 클라이언트 프로젝트는 모두 동일한 게임 엔진 프레임워크의 정적 라이브러리를 참조하며, 컴포넌트는 해당 프레임워크의 컴포넌트 베이스 클래스를 상속받아 사용합니다.