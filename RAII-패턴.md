Vulkan과 같은 큰 API는 RAII 패턴으로 리소스를 관리해주어야 한다고 한다.

그럼 RAII 패턴이란 무엇일까?

- - -

RAII(Resource Acquisition Is Initialization)은 유명한 design pattern 중의 하나로 C++ 언어의 창시자인 Bjarne Stroustrup에 의해 제안되었다.

RAII 패턴은 C++ 같이 개발자가 직접 resource 관리를 해주어야 하는 언어에서 leak 을 방지하기 위한 중요한 기법으로

해당 리소스의 사용 scope이 끝날 경우에 자동으로 해제를 해주며 exception이 발생하거나 하는 경우에도 획득한 자원이 해제됨을 보장하여 안전한 코드를 작성할 수 있다.

[출처](https://wendys.tistory.com/11)

- - -

대표적인 예시로는 C++ STL의 스마트 포인터들이 있다.

