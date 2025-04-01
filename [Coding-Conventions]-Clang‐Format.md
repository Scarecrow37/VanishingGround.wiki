# Format

BasedOnStyle: Microsoft

ColumnLimit: 80

AlwaysBreakTemplateDeclarations: Yes

AllowShortBlocksOnASingleLine: Empty

AllowShortFunctionsOnASingleLine: Inline

PointerAlignment: Left
ReferenceAlignment: Left

IndentWidth: 4

TabWidth: 4

AlignConsecutiveAssignments: true

AlignConsecutiveDeclarations: true

# Description

## BasedOnStyle

구성에서 구체적으로 설정되지 않은 모든 옵션에 사용되는 스타일입니다.

### LLVM

[[LLVM Coding Standards — LLVM 21.0.0git documentation](https://llvm.org/docs/CodingStandards.html)](https://llvm.org/docs/CodingStandards.html)

LLVM 코딩 스타일을 기준으로 합니다.

### Google

[[Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)](https://google.github.io/styleguide/cppguide.html)

Google 코딩 스타일을 기준으로 합니다.

### Chromium

[[Chromium coding style](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/styleguide/styleguide.md)](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/styleguide/styleguide.md)

Chromium 코딩 스타일을 기준으로 합니다.

### Mozilla

[Coding style — Firefox Source Docs  documentation](https://firefox-source-docs.mozilla.org/code-quality/coding-style/index.html)

Mozilla 코딩 스타일을 기준으로 합니다.

### WebKit

[[Code Style Guidelines](https://www.webkit.org/code-style-guidelines/)](https://www.webkit.org/code-style-guidelines/)

WebKit 코딩 스타일을 기준으로 합니다.

### Microsoft

[[.NET code style rule options - .NET](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/code-style-rule-options)](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/code-style-rule-options)

Microsoft 코딩 스타일을 기준으로 합니다.

### GNU

[[GNU Coding Standards](https://www.gnu.org/prep/standards/standards.html)](https://www.gnu.org/prep/standards/standards.html)

GNU 코딩 스타일을 기준으로 합니다.

## ColumnLimit(Unsigned)

열 제한 글자 수입니다.

## AlwaysBreakTemplateDeclarations(**BreakTemplateDeclarations)**

템플릿 선언부의 개행 여부입니다.

### Leave

신경 쓰지 않습니다.

```cpp
template <typename T>
T foo() {
}
template <typename T> T foo(int aaaaaaaaaaaaaaaaaaaaa,
                            int bbbbbbbbbbbbbbbbbbbbb) {
}
```

### No

템플릿 선언 이후 개행하지 않습니다.

```cpp
template <typename T> T foo() {
}
template <typename T> T foo(int aaaaaaaaaaaaaaaaaaaaa,
                            int bbbbbbbbbbbbbbbbbbbbb) {
}
```

### MultiLine

여러줄의 함수 선언만 개행합니다.

```cpp
template <typename T> T foo() {
}
template <typename T>
T foo(int aaaaaaaaaaaaaaaaaaaaa,
      int bbbbbbbbbbbbbbbbbbbbb) {
}
```

### Yes

템플릿 선언 이후 항상 개행합니다.

```cpp
template <typename T>
T foo() {
}
template <typename T>
T foo(int aaaaaaaaaaaaaaaaaaaaa,
      int bbbbbbbbbbbbbbbbbbbbb) {
}
```

## AllowShortBlocksOnASingleLine(ShortBlockStyle)

짧은 내용의 코드 블럭을 한줄로 표현합니다.

### Never

코드 블럭을 항상 개행합니다.

```cpp
while (true) {
}
while (true) {
  continue;
}
```

### Empty

빈 코드 블럭만 한줄 표현합니다.

```cpp
while (true) {}
while (true) {
  continue;
}
```

### Always

짧은 코드 블럭까지 한줄 표현합니다.

```cpp
while (true) {}
while (true) { continue; }
```

## AllowShortFunctionsOnASingleLine(ShortFunctionStyle)

짧은 함수를 한줄로 표현합니다.

### None

모든 함수 블록을 개행합니다.

### InlineOnly

클래스 내의 인라인 함수만 한줄로 표현합니다.

```cpp
class Foo {
  void f() { foo(); }
};
void f() {
  foo();
}
void f() {
}
```

### Empty

빈 블록의 함수만 한줄로 표현합니다.

```cpp
void f() {}
void f2() {
  bar2();
}
```

### Inline

클래스 내의 인라인 함수와 빈 블록의 함수만 한줄로 표현합니다.

```cpp
class Foo {
  void f() { foo(); }
};
void f() {
  foo();
}
void f() {}
```

### All

모든 합수를 한줄로 표현합니다.

```cpp
class Foo {
  void f() { foo(); }
};
void f() { bar(); }
```

## PointerAlignment(PointerAlignmentStyle)

포인터 기호(*)와 참조 기호(&)의 정렬 스타일입니다.

### Left

왼쪽 정렬합니다.

```cpp
int* a;
```

### Right

오른쪽 정렬합니다.

```cpp
int *a;
```

### Middle

중앙 정렬합니다.

```cpp
int * a;
```

## **ReferenceAlignment(ReferenceAlighmentStyle)**

참조 기호(&)의 정렬 스타일입니다.(PointerAlignment의 참조를 재정의합니다.)

### Pointer

“PointerAlignment” 정렬 방식을 따라갑니다.

### Left

왼쪽 정렬합니다.

```cpp
int& a;
```

### Right

오른쪽 정렬합니다.

```cpp
int &a;
```

### Middle

중앙 정렬합니다.

```cpp
int & a;
```

## IndentWidth(Unsigned)

들여쓰기의 열 개수를 지정합니다.

```cpp
IndentWidth: 4

void f() {
    someFunction();
    if (true, false) {
        f();
    }
}
```

## TabWidth(Unsigned)

탭 간격의 열 개수를 지정합니다.

## AlignConsecutiveAssignments(AlignConsecutiveStyle)

대입 연산자를 기준으로 정렬합니다.

```cpp
int a            = 1;
int somelongname = 2;
double c         = 3;
```

### Option:Enabled(bool)

전체 기능에 대한 활성화 여부입니다.

```cpp
#define SHORT_NAME       42
#define LONGER_NAME      0x007f
#define EVEN_LONGER_NAME (2)
#define foo(x)           (x * x)
#define bar(y, z)        (y + z)

int a            = 1;
int somelongname = 2;
double c         = 3;

int aaaa : 1;
int b    : 12;
int ccc  : 8;

int         aaaa = 12;
float       b = 23;
std::string ccc;
```

### Option:AcrossEmptyLines(bool)

빈 행을 건너뛰어 정렬합니다.

```cpp
true:
int a            = 1;
int somelongname = 2;
double c         = 3;

int d            = 3;

false:
int a            = 1;
int somelongname = 2;
double c         = 3;

int d = 3;
```

### Option:AcrossComments(bool)

주석을 건너뛰어 정렬합니다.

```cpp
true:
int d    = 3;
/* A comment. */
double e = 4;

false:
int d = 3;
/* A comment. */
double e = 4;
```

### Option:AlignCompound(bool)→AlignConsecutiveAssignments

복합 대입 연산자를 대입 연산자와 같이 정렬합니다.

```cpp
true:
a   &= 2;
bbb  = 2;

false:
a &= 2;
bbb = 2;
```

### Option:PadOperators(bool)→AlignConsecutiveAssignments

연산자의 길이를 정렬 기준으로 포함합니다.

```cpp
true:
a   >>= 2;
bbb   = 2;

a     = 2;
bbb >>= 2;

false:
a >>= 2;
bbb = 2;

a     = 2;
bbb >>= 2;
```

## **AlignConsecutiveDeclarations(AlignConsecutiveStyle)**

연속 선언을 정렬하는 스타일입니다.

### Option:Enabled(bool)

전체 기능에 대한 활성화 여부입니다.

```cpp
#define SHORT_NAME       42
#define LONGER_NAME      0x007f
#define EVEN_LONGER_NAME (2)
#define foo(x)           (x * x)
#define bar(y, z)        (y + z)

int a            = 1;
int somelongname = 2;
double c         = 3;

int aaaa : 1;
int b    : 12;
int ccc  : 8;

int         aaaa = 12;
float       b = 23;
std::string ccc;
```

### Option:AcrossEmptyLines(bool)

빈 행을 건너뛰어 정렬합니다.

```cpp
true:
int a            = 1;
int somelongname = 2;
double c         = 3;

int d            = 3;

false:
int a            = 1;
int somelongname = 2;
double c         = 3;

int d = 3;
```

### Option:AcrossComments(bool)

주석을 건너뛰어 정렬합니다.

```cpp
true:
int d    = 3;
/* A comment. */
double e = 4;

false:
int d = 3;
/* A comment. */
double e = 4;
```

### Option:AlignFunctionDeclarations(bool)→AlignConsecutiveDeclarations

함수 선언부의 반환 타입을 기준으로 정렬합니다.

```cpp
true:
unsigned int f1(void);
void         f2(void);
size_t       f3(void);

false:
unsigned int f1(void);
void f2(void);
size_t f3(void);
```

### Option:AlignFunctionPointers(bool)→AlignConsecutiveDeclarations

함수 포인터의 반환 타입을 기준으로 정렬합니다.

```cpp
true:
unsigned i;
int     &r;
int     *p;
int      (*f)();

false:
unsigned i;
int     &r;
int     *p;
int (*f)();
```

# 참고

## 공식 문서

[[Welcome to Clang's documentation! — Clang 21.0.0git documentation](https://clang.llvm.org/docs/index.html)](https://clang.llvm.org/docs/index.html)

## MSDN

[[옵션, 텍스트 편집기, C/C++, 서식 - Visual Studio (Windows)](https://learn.microsoft.com/ko-kr/visualstudio/ide/reference/options-text-editor-c-cpp-formatting?view=vs-2022)](https://learn.microsoft.com/ko-kr/visualstudio/ide/reference/options-text-editor-c-cpp-formatting?view=vs-2022)

## Blog(SCRIPTS BY)

[[개발 시간을 줄여주는 코드 포매터(Code Formatter)와 그 종류(Clang-Format, Black 등)](https://nx006.tistory.com/62)](https://nx006.tistory.com/62)

## Clang-Format Configurator

[[clang-format configurator](https://zed0.co.uk/clang-format-configurator/)](https://zed0.co.uk/clang-format-configurator/)