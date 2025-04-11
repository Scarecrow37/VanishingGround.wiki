# ❌ 현재 사용하지 않습니다.

# **File**

[clang-tidy.txt](https://github.com/user-attachments/files/19659413/clang-tidy.txt)

## **적용 방법**

1. 위 파일을 다운로드 받습니다.
2. 파일 명은 공백, 확장자는 .clang-tidy으로 바꿉니다. (".clang-tidy")
3. Solution Root Directory에 파일을 복사합니다.
4. Visual Studio에서 경고가 뜨는 것을 보며 기뻐합니다.

# Format

```
Checks: 'readability-identifier-naming'
CheckOptions:

  - key:             readability-identifier-naming.MacroDefinitionCase
    value:           UPPER_CASE
  - key:             readability-identifier-naming.ConstexprVariableCase
    value:           UPPER_CASE
  - key:             readability-identifier-naming.GlobalVariableCase
    value:           camelCase
  - key:             readability-identifier-naming.ConceptCase
    value:           CamelCase
  - key:             readability-identifier-naming.NamespaceCase
    value:           CamelCase

# Function
  - key:             readability-identifier-naming.FunctionCase
    value:           CamelCase
  - key:             readability-identifier-naming.ConstantParameterCase
    value:           camelCase
  - key:             readability-identifier-naming.ParameterCase
    value:           camelCase
  - key:             readability-identifier-naming.ParameterPackCase
    value:           camelCase
  - key:             readability-identifier-naming.PointerParameterCase
    value:           camelCase
  - key:             readability-identifier-naming.LocalVariableCase
    value:           camelCase
  # Exclude from scanning
  - key:             readability-identifier-naming.FunctionIgnoredRegexp
    value:           "main"

# Struct
  - key:             readability-identifier-naming.StructCase
    value:           CamelCase

# Template
  - key:             readability-identifier-naming.TemplateParameterCase
    value:           CamelCase

# Enum
  - key:             readability-identifier-naming.EnumCase
    value:           CamelCase
  - key:             readability-identifier-naming.EnumConstantCase
    value:           UPPER_CASE

# Union
  - key:             readability-identifier-naming.UnionCase
    value:           CamelCase

# Typedef
  - key:             readability-identifier-naming.TypeAliasCase
    value:           CamelCase
  - key:             readability-identifier-naming.TypedefCase
    value:           CamelCase

# Class
  - key:             readability-identifier-naming.AbstractClassCase
    value:           CamelCase
  - key:             readability-identifier-naming.AbstractClassPrefix
    value:           I
  - key:             readability-identifier-naming.ClassCase
    value:           CamelCase
  - key:             readability-identifier-naming.ClassConstantCase    # Class static const
    value:           UPPER_CASE
  - key:             readability-identifier-naming.ClassMemberCase
    value:           CamelCase
  - key:             readability-identifier-naming.PrivateMemberCase
    value:           camelCase
  - key:             readability-identifier-naming.PrivateMemberPrefix
    value:           _
  - key:             readability-identifier-naming.ConstantMemberCase
    value:           UPPER_CASE
  - key:             readability-identifier-naming.ClassMethodCase
    value:           CamelCase

  - key:             readability-identifier-naming.IgnoreMainLikeFunctions
    value:           1
```

# 토대

clang-tidy의 기본 토대는 Vanishing Ground 프로젝트에서 정한 [C++ Coding Conventions](https://www.notion.so/C-Coding-Conventions-1c9934e37641805f89dbee13c10b1a87?pvs=21) 이며, 해당 규칙에 의거하여 작성되었습니다.

# 참고

## 공식 문서

[Clang-Tidy — Extra Clang Tools 21.0.0git documentation](https://clang.llvm.org/extra/clang-tidy/)

## MSDN

[Visual Studio에서 Clang-Tidy 사용](https://learn.microsoft.com/ko-kr/cpp/code-quality/clang-tidy?view=msvc-170)

## Blog(SCRIPTS BY)

[C++ 정적 코드 분석하기 - clang-tidy, cppcheck, 컴파일 옵션](https://nx006.tistory.com/37)