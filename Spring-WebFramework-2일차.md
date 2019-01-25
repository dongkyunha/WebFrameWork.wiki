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

같은 이름의 맵핑이 있을때, 맵핑의 메소드 방식에따라서도 구분이 된다.(get방식, post방식)
ex) 같은 이름일때,
@RequestMapping(value="/insert_form.do", method=RequestMethod.POST)
@RequestMapping(value="/insert_form.do", method=RequestMethod.GET)

커맨드객체 = 뷰에서 입력한 데이터를 객체를 이용해서 저장하기 위함.
단, 보내는 밸류의 네임과 받는 객체의 변수명이 같아야 들어감.

Persistence Framework

mybatis 를 쓰기위해 라이브러리를 가져오는건 spring-jdbc, mybatis, mybatis-spring 3가지 라이브러리를 가져온다.

또한 사용하기위해 mybatis-config파일을 연결시켜줘야한다.(스프링 컨테이너에)
<!-- mybatis setting -->
<bean id="sqlSessionTemplate" class="org.mybatis.spring.SqlSessionTemplate">
	<constructor-arg name="sqlSessionFactory" ref="sqlSessionFactory"/>
</bean>
<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
	<property name="dataSource" ref="dataSource"/>
	<property name="configLocation" value="/WEB-INF/mybatis-config.xml"/>
</bean>
<bean id="dataSource" class="org.springframework.jndi.JndiObjectFactoryBean">
	<property name="jndiName" value="jdbc/oracle"/>
	<property name="resourceRef" value="true"/>
</bean>