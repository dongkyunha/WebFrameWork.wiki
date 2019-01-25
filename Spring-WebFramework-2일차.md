면접시에 스프링을 써서 전과 달라진점을 말할수 있어야 한다.

-쓰기전에는 ~~~~했지만 쓰고나서는 그래서 ~~~~.

스프링컨테이너 Bean 안에서 객체는 ref, 파라미터값은 value을 쓴다.

핵심관심사항을 실행할때 공통적인 메소드를 실행하기에 중복되는 코드가 많기 때문에 관리하기위해
코드를 유연하고 코스트비용을 줄이기 위해 사용됩니다. 그래서 이와같은 구현을 적용해보았습니다. 등등

스프링에서 Dispatcher Servlet 는 MVC에서 Controller 기능을 한다.
Dispatcher servlet은 xml이 필요하다.(조건을 주기위해)

handler Mapping(맵핑방법을 묻는다)은 url찾아주는 방법이 다양하다.

controller 는 뷰와 데이터, 갈 위치를 설정해줘야 한다.

ViewResolver 는 View 의 타입을 선택할수 있게 도와준다.

부모스프링컨테이너 listener 가 있고 그 밑으로 servlet 하위 호환이 있다.

controller 에 메소드 하나가 추가될때마다 하나의 jsp와 ??? 가 추가된다.

@requestmapping 에서 modelandview 가 아닌 String 이나 반환값이 다를때,

파라미터로 model을 선언하여 값을 넣는다. (그럼 view단에서 값을 받아올수 있다.)

