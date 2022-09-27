# Code Convention(코딩 스타일)

#### 목차

1. 개요
2. 명명법
   0. 파일 확장자
   1. 변수
   2. 상수
   3. 네임스페이스(namespace)
   3. 일반 객체(클래스, 구조체) 및 함수
   4. 전용 매개변수
   5. 추상 클래스 및 인터페이스
   6. 열거 클래스(enum class)
   7. goto
3. 들여쓰기, 중괄호 및 띄어쓰기 규칙
   1. 들여쓰기(Indent)
   2. 중괄호
   3. 띄어쓰기
   4. 개행(New Line)
4. 주석(Comment)
5. 변수/함수
6. 객체(클래스, 구조체)
7. 네임스페이스(namespace)
8. 쉐이더 파일
9. 참고

## 1. 개요

본 문서는 프로그래머 간 **C++ 코딩 스타일 통일을 위한 코드 작성 규칙 문서**입니다.

모든 코드는 가독성을 1순위로 하되 해당 규칙을 원칙으로 작성하며, 위반 사항을 발견한 경우 Code Review를 통해 지적합니다.

본 문서에 명시된 규칙은 프로그래밍 파트 간 협의에 따라 추가/삭제/수정될 수 있습니다.

## 2. 명명법

### 2.0. 파일 확장자

일반적으로 Source와 Header가 구분된 경우 각각 `*.cpp`와 `*.h`로 명명합니다.

만약 Header-Only 파일일 경우 헤더 내에 **함수의 정의**가 존재할 경우 `*.hpp`로, 선언과 데이터만 존재할 경우 `*.h`로 명명합니다.

### 2.1. 변수(Variable)

**모든 변수**는 **카멜 표기법(camelCasing)** 을 사용합니다.

```c++
int maxX;
int g_startY;
POINT m_deltaPos;
```

**모든 불 대수 변수**는 구분자를 제외한 변수명 앞에 `b`를 붙이고, 가능하면 긍정 의문문으로 작성합니다.

```c++
bool bIsEmpty = true;

class Renderer
{
private:
    bool m_bIsOptimized = false; // OK
    bool m_bCantRender = true;	 // Wrong. 부정적인 이름으로 작성 금지
};

void Foo()
{
    bool bCheck[4]={false}	// OK. 그러나 권장되진 않음.
}
```

**모든 포인터 변수**는 참조 깊이만큼 구분자를 제외한 변수명 앞에 `p`를 붙입니다. 

```c++
Renderer* g_pRenderer;

class Renderer
{
private:
    Camera* m_pCamera;
    char** m_ppBits;    // 이중 포인터는 두 번 참조하므로 pp
public:    
    void SetBuffer();
};

void Renderer::SetBuffer(char** ppBits)
{
    ppBits = new char*[30];	
    for (int i = 0; i < 30; i++)
    {
    	ppBits[i] = new char[30];    
    }
    m_ppBits = ppBits;
}
```

**로컬 변수와 매개변수, 구조체 멤버 변수**는 앞에 별도의 구분자를 가지지 않습니다

```c++
void Foo(int someVariable)
{
    int maxX;
    std::vector<int> distOfVertex;
}

struct Position
{
    int x;
    int y;
};
```

**클래스 멤버 변수**는 앞에 `m_` 구분자를 가집니다.

```c++
class Vector
{
private:
    float m_x;
    float m_y;
    float m_z;
};
```

**static 멤버 변수**는 앞에 `s_` 구분자를 가집니다.

```c++
class Matrix
{
private:
    static int s_row;
    static Matrix* s_pInstance;
    //...
};
```

**전역 변수(Global Variable)** 는 앞에 `g_` 구분자를 가집니다.

```c++
#include "../Core/Renderer"

Renderer* g_pRenderer;

int main()
{
	//...    
}
```

**goto label**은 앞에 `lb_` 구분자를 가집니다.

```c++
void Foo()
{
    bool bResult = false;
    
    if (SomethingFailed())
    {
	goto lb_return;
    }
    bResult = true;
    
lb_return:
    return bResult;
}
```

### 2.2. 상수(Constant)

**모든 상수**는 오직 대문자, 밑줄 기호`_`만을 사용해 명명합니다.

```c++
constexpr MAX_VERTEX_SIZE{1024};
const float FPS{60.0f};
```
### 2.3. 네임스페이스(Namespace)
**네임스페이스(Namespace)** 는 오직 소문자만을 사용해 명명합니다.

```c++
namespace Kepler {    // Wrong
    // declare something..
}

namespace kepler {    // OK.
    // declare somethin
}
```


### 2.4. 일반 객체(클래스, 구조체) 및 함수

**객체(클래스, 구조체)** 와 **모든 함수**는 **파스칼 표기법(PascalCasing)** 을 사용합니다.

```c++
void DoSomething()
{
    // do something
};

class SomethingClass
{
    //...
};

struct SomethingStruct
{
    //...
};
```

**값을 설정하거나 반환하는** 함수는 어떤 값을 설정/반환하는지 명확히 알 수 있게 명명합니다.

```c++
class Camera
{
private:
    float m_fovY;
    float m_aspect;
    
public:
    void SetFovY(float fovY);
    void SetAspect(float aspect);
    
    float GetFovY() const;
    float GetAspect() const;
};
```

### 2.4. 전용 매개변수

함수 내부에서 참조되거나 복사되기만 하고 값이 변경되지 않는 포인터 변수의 경우 변수명 앞에 `In`을 붙이고, 필요 시 [\_In\_](https://docs.microsoft.com/ko-kr/cpp/code-quality/understanding-sal?view=msvc-170)을 작성합니다.

반대로 함수 내부에서 반드시 할당받거나 참조할 대상이 정해져야 하는(함수 호출 후에 nullptr를 가지면 안 되는) 포인터 변수의 경우 변수명 앞에 `Out`을 붙이고, 필요 시 [\_Out\_](https://docs.microsoft.com/ko-kr/cpp/code-quality/understanding-sal?view=msvc-170)을 작성합니다.

```c++
bool CalculateClipArea(const int* pInSrc, const int* pOutSrc, int* pOutSrc, int* pOutDest)
{
    //...
}

void CopyContainer(_In_ const int* pSrcBuffer, _Out_ int* pDestBuffer, const int size)
{
    pDestBuffer = new int[size];
    for (int i = 0; i < size; i++)
    {
	pDestBuffer[i] = pSrcBuffer[i];
    }
}
```

### 2.5. 추상 클래스 및 인터페이스

**인터페이스(Interface)** 는 클래스 이름 앞에 `I`를 붙입니다.

```c++
class IDrawable
{
    //...
};
```

### 2.6. 열거체

**열거 클래스**는 클래스 이름 앞에 `E`를 붙이고, 내부 변수는 파스칼 케이스(PascalCasing) 형태로 작성합니다. **열거체**의 경우 따로 E를 붙이지 않습니다.

```c++
enum Color
{
    Red=0,
    Green,
    Blue,
};

enum class ETrafficLight
{
    RedLight=0,
    GreenLight,
    BlueLight,
};
```

## 3. 들여쓰기 및 중괄호 규칙
### 3.1. 들여쓰기
**코드 작성 시 들여쓰기(Indent)** 는 공백 4칸을 사용합니다.

- **스페이스바 4회 사용**을 권장하나, **탭(Tab)** 의 경우 입력 시 **에디터 상에서 공백 4회가 입력되도록 설정(Visual Studio 기본 설정)** 되어 있다면 사용해도 무방합니다.

```c++
class ExampleClass
{
  int twoSpace;		// Wrong
    int fourSpace;	// OK
    int oneTab;		// OK
};
```

또한 짧은 문장이라 할 지라도 새로운 코드는 다음 줄에 작성합니다.

```c++
if (shortStatementOnSingleLine) break;	// Wrong
else
    break;	// OK
```

**모든 레이블(switch, goto, 접근 제한자 등)** 은 스코프 내에서 들여쓰기를 하지 않습니다.

```c++
class ExampleClass
{
    private:		// Wrong
public:			// OK
};

void foo()
{
    char c;
    switch(c)
    {
    case 'A':		// OK
        break;
        case 'B':	// Wrong
            break;
	default:	// OK
    }
    
    bool bResult = false;
    if (SomethingFailed())
    {
	goto lb_return;
    }
    bResult = true;
    
lb_return:
    return bResult;
}
```

### 3.2. 중괄호
중괄호는 기본적으로 **BSD Style**로 작성합니다.
**BSD Style**은 여는 중괄호를 새 줄에 배치하며, 닫는 중괄호는 여는 중괄호와 다른 줄에 배치합니다.

```c++
void Foo(){	// Wrong
    // do something
}

void Bar()	// OK
{
    
}

while (true){	// Wrong
    
}

if (true) 
{/*...*/}	//Wrong

while (true)	// OK 
{
    
}
```

**Namespace**, **Lambda**의 경우 시작하는 중괄호를 같은 줄에 배치합니다.
```c++
#include <functional>
#include <iostream>

namespace hs {
    class SomethingClass
    {
        //...
    public:
        void Foo() const;
    };

    void SomethingClass::Foo() const
    {
        std::function<void()> f = []()->void {
            std::cout << "Hello World" << std::endl;
        };

        f();
    }
}
```

**모든 조건/반복문**은 반드시 중괄호를 포함합니다(단일문으로 작성하지 않습니다).

```c++
int sum = 0;

while(sum < 10)
    sum++;			// Wrong

while (sum > 0)
{
    sum--;			// OK
}
```

### 3.3. 띄어쓰기
**조건문, 반복문의 시작하는 괄호**는 키워드와 한 칸 띄어 씁니다.
```c++
for(int i = 0; i < 3; i++)    // Wrong
{
    // Loop somthing
}

for (int i = 0; i < 3; i++)    // OK
{
    // Loop something
}
```
### 3.4. 개행(New Line)
기본적으로 모든 코드는 한 줄당 하나씩 작성합니다. 
```c++
// Wrong
int a = 3; a += 4;  

// OK
int b = 3;  
b += 4;    

```

함수의 경우 스코프 중괄호를 새 줄에서부터 시작합니다. 다만 짧은 함수나 조건문은 시그니처와 **같은 줄에 한 줄로 작성**할 수 있습니다.  
이 때, 한 줄로 작성하더라도 중괄호는 생략할 수 없습니다!
```c++
void Foo()  // OK
{
    //...
    //...
    //...
}

void Bar() { /*...*/ } // OK

// OK
if(m_pDevice)
{
    m_pDevice->Release();
    m_pDevice = nullptr;
}

// OK
if(m_pContext) { m_pContext->Release(); }

// Wrong. 중괄호를 생략하지 않습니다.
if(m_pSwapChain) m_pSwapChain->Release();
```

## 4. 주석(Comment)

**한 줄 주석**은 다음 줄로 넘어가지 않을 정도의 길이인 경우 문장 옆에 작성 가능합니다.

```c++
int age = 3;		// 주석이 한 줄 안에 모두 보일 수 있으면 옆에 써도 OK
```

그 외의 모든 주석은 문장 위에 작성합니다.

```c++
// World Space를 Camera Space로 변경하기 위한 Model Matrix를 계산하는 함수
// eye: 카메라의 위치
// at: 카메라가 응시하는 지점
// worldUp: World Space상의 y basis
Mat4f LookAt(Vec3f eye, Vec3f at, const Vec3f worldUp = Vec3f(0.0f, 1.0f, 0.0f))
{
    //...
}
```
**추후 구현해야 할 기능**에 대해 알리는 주석 앞에는 `TODO:` 키워드를 작성합니다.  
**추후에 있을 추가 구현이나 함수 리팩토링 시 주의해야 할 사항**에 대해 알리는 주석 앞에는 `NOTICE:` 키워드를 작성합니다.  
```c++
void OnUpdate()
{
    // TODO: Update Loop마다 수행할 작업을 작성합니다.
}
//...

// NOTICE: EntryPoint 헤더는 반드시 가장 마지막에 추가되어야 합니다!!
#include "Core/EntryPoint.h"
```

## 5. 변수/함수

**auto**는 **코드를 처음 읽는 사람도 선언 문장만으로 타입 유추가 가능할 정도로 명확한 경우에만 사용**합니다.

```c++
auto pRenderer = new Renderer;	// OK. 이 줄만 봐도 pRenderer가 Renderer* 타입인 걸 알 수 있음.

for (auto iter* = v.begin(); iter!= v.end(); iter++){	// OK. iter가 stl iterator인걸 알 수 있음.
    //...
}
//...
for (int i=0;i<container.size();i++){
    auto next = contaier[i].first;	// Wrong. 명확한 유추가 불가능함.
}
```

**`NULL`** 을 사용하지 않고 타입에 맞게 구분해 사용합니다.

* 문자(character) = `'\0'`
* 주소(pointer) = `nullptr`
* 정수(integer) = `0`

```c++
char frameText[] = NULL;	// Wrong
char* pBuffer = NULL;		// Wrong
int data = NULL;		// Wrong


char frameText[] = {'\0'};	// OK
char* pBuffer = nullptr;	// OK
int data = 0;			// OK
```

**포인터 연산자** 혹은 **참조자 선언 연산자**는 키워드에 붙입니다.

```c++
int *p = nullptr;		// Wrong
int &ref = a;			// Wrong

int* p = nullptr;		// OK
int& ref = a;			// OK
```



## 6. 객체(클래스, 구조체)

**구조체** 는 접근 제한자를 사용하지 않으며, 연산자 오버로딩 또는 그에 준하는 함수(ex. 벡터의 norm, 외적, 내적 등)를 제외하고 함수를 가지지 않습니다.

**생성자**의 **Initializer-List**는 한 줄에 하나씩 작성합니다.

```c++
SomethingClass::SomethingClass(const int a, const int b, const int c)
    : m_a(a)
    , m_b(b)
    , m_c(c)
{
	//...        
}
```

**복사 생성자**, **이동 생성자**는 반드시 직접 구현한 것만 사용합니다.

**`override`**, **`final`** 키워드를 반드시 사용합니다.  

**`virtual`** 함수의 경우 최초의 함수가 아니라 `override` 혹은 `final` 선언된 함수라 하더라도 코드 가독성을 위해 앞에 반드시 `virtual`키워드를 명시합니다.
```c++
class BaseClass
{
protected:
    virtual void Foo() = 0;    
    virtual void Bar() = 0;
};

class FirstDerivedClass : public BaseClass
{
protected:
    virtual void Foo() override;  // OK. override function이지만 여전히 virtual을 명시합니다.
    void Bar() final;             // WRONG. override/final 함수는 virtual을 작성하지 않아도 돌아가지만 코드 가독성을 위해 virtual을 반드시 붙입시다.
};

class SecondDerivedClass : public FirstDerivedClass
{
public:
    virtual void Foo() final;     // OK.
};
```

## 7. 네임스페이스(namespace)
**using namespace 구문은 절대 헤더 단위로 작성하지 않습니다.**

## 8. 쉐이더 파일(Shaders)
쉐이더 파일의 엔트리 함수는 모두 **main**으로 명명합니다.  

쉐이더 파일명은 가장 앞 두 글자를 쉐이더 프로그램 종류로 명명합니다.  

쉐이더 파일의 확장자는 `*.hlsl` 또는 `*.glsl`로 지정합니다.
* Vertex Shader = VS~
* Hull Shader = HS~
* Domain Shader = DS~
* Pixel Shader = PS~
* Compute Shader = CS~

* Fragment Shader = FS~
## 9. 참고
[C++ 코딩 표준 - Pope Kim](https://docs.popekim.com/ko/coding-standards/cpp)  

[Unreal Engine Coding Standard](https://docs.unrealengine.com/4.27/en-US/ProductionPipelines/DevelopmentSetup/CodingStandard/)

