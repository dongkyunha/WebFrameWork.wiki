Spring공부 1일차(기존 4 버전을 하고 나중에 5버전을 진행한다.)

사용하는 기술이 바뀔수도 있다.

스프링 오리엔테이션을 3일정도 진행(4버전)

maven, logforj? 등등

스프링 끝나고 파이널 프로젝트 진행(스프링 기반, 메이븐 기반, 테스트 기반)

스프링 장점 
1. DI(Dependency Injection) 지원
2. AOP(Aspect Oriented Programming) 지원
3. POJO(Plain Old Java Object) 지원
4. JDBC를 위한 API 지원

메이븐프로젝트는 라이브러리 버전을 관리하기위해 쓰고있다

의존성주입 (DI) 느슨한결합이 주요강점 
-DAO의 객체를 의존관계만 주입해놓는다.

Spring 설정파일
-configration 파일이라고 한다.(xml로도 가능하고 java파일로도 가능하다)

Spring Container 를 생성(interface)하면 그안에 beans가 있다.
<constructor-arg> 방식 => Bean의 하위태그로 설정하며 bean객체 또는 값을 생성
<property> 방식 => Bean의 하위태그로 설정한 bean객체 또는 값을 property를 통해 주입

ex)
<bean id=“dao” class=“spring.di.model.OracleDAO”/> //객체 정의
<bean id=“service” class=“spring.di.model.service.BusinessService”> <constructor-argref=“dao”> </bean> //service에게 정의된 객체 dao를 넘김

ex)
<bean id=“dao” class=“spring.di.model.OracleDAO”/> //Bean 객체주입
<bean id=“service” class=“spring.di.model.service.BusinessService”> < property name=“dao” ref=“dao”> </bean> // name 은 service의 객체이름과 같아야 하고 ref는 위의 bean객체 id와 같아야 한다.

@Service => 서비스객체
@Controller => 컨트롤러
@Repository => dao 객체
@Conponent => 
데이터 타입을 가지고 스프링컨테이너에서 불러온다.(같은 데이터타입을)

오토와이어의 경우 dao 객체가 여러개면 가져올수있는 타입이 많아 오류가 일어난다.

객체 생성법
1. 명시적(DI) xml (BeanFactory factory = new GenericXmlApplicationContext(resource);)
2. 자동 @ 써서 진행(xml) (ApplicationContext factory = new GenericXmlApplicationContext(resource);) 
어노테이션이 정의되었던 부분만 부른다. @Repository @Autowired @inject 를 이용해서 연결
3. java에서 진행 (ApplicationContext factory = new AnnotationConfigApplicationContext(Factory.class);)

Spring AOP 용어
Aspect - 여러객체에서 공통관심사항
**JoinPoint - Aspect가 적용 될 수 있는 시점
**Pointcut - 공통 관심사항이 적용될 JoinPoint
Advice - 어느 시점에 어떤 공통 관심기능(Aspect)을 적용할지 정의
Weaving - 어떤 Advice를 어떤 Pointcut에 적용시킬것인지

pom.xml 에 dependency 를 넣는다(lib를 위해) - https://mvnrepository.com
xml이 여러개일경우 배열방식을 이용해 Factory에 넣는다

ex)
String[] config = {
		"applicationContext.xml", "commonConcern.xml"
};
ApplicationContext factory = new ClassPathXmlApplicationContext(config);