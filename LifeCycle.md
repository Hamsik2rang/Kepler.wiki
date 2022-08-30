# LifeCycle
이 페이지는 Kepler Engine으로 개발된 어플리케이션의 시작부터 종료까지의 내부 흐름을 설명합니다.
## Whole Sequence
![](https://github.com/Hamsik2rang/Kepler/blob/main/Documents/LifeCycle/Kepler-Lifecycle.png?raw=true)
전체 흐름은 위와 같습니다.

## Initialize Sequence
![](https://github.com/Hamsik2rang/Kepler/blob/main/Documents/LifeCycle/Init%20Sequence.png?raw=true)  

어플리케이션 실행 시 엔진 모듈들을 초기화합니다.  
초기화 순서는 위 시퀀스 흐름대로 진행됩니다.
각 모듈들을 초기화하는 과정에서 초기화되는 모듈의 서브모듈(Submodules)들이 함께 초기화되며, 위 도식에는 표현되어 있지 않습니다.
GUI 모듈의 경우 ImGui 외부 라이브러리를 이용하므로 GUI Backend부분의 초기화는 엔진과 별개로 진행됩니다.

## Main Sequence
![](https://github.com/Hamsik2rang/Kepler/blob/main/Documents/LifeCycle/main%20sequence.png?raw=true)  

엔진의 메인 시퀀스입니다.
초기화가 끝난 후 메인 루프가 시작되며, 어플리케이션 종료 이벤트가 발생하기 전까지 반복됩니다.
메인 루프는 다음 순서로 진행됩니다.
1. 컨텍스트를 초기화합니다.
2. OnEvent(): 이전 루프가 진행되는 동안 이벤트 큐에 쌓인 이벤트를 처리합니다.
3. OnUpdate(): 프레임 업데이트를 진행합니다.
4. OnRender(): 게임 화면을 렌더링합니다.
5. OnGUIRender(): GUI를 렌더링합니다.
6. 컨텍스트를 업데이트합니다.
  
클라이언트는 (2)~(5) 과정을 직접적으로 엔진에게 요청하며, (1)과 (6) 과정은 엔진 내부에서 작동합니다.

## Release Sequence
엔진의 릴리즈 시퀀스입니다.
어플리케이션이 종료하기 직전 엔진은 모듈들을 릴리즈함으로써 자원을 반납합니다.  
이 때 대부분의 모듈은 [스마트 포인터](https://docs.microsoft.com/ko-kr/cpp/cpp/smart-pointers-modern-cpp?view=msvc-170)에 의해 관리되므로 별도의 릴리즈 순서가 존재하지 않으며, 암시적으로 진행됩니다.  

예외적으로 Audio 모듈의 경우 thread를 사용하므로 각 thread를 joining하는 과정이 명시적으로 수행됩니다.  
그러나 Client-side에서 직접 수행되지 않으므로, 사용자는 이를 명시적으로 요청할 필요가 없습니다.