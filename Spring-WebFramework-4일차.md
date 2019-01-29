# 5버전 1일차

servlet-context => MVC관련 내용만 넣는다 root-context => MVC외의 내용은 여기가 넣는다.

spring legacy project를 생성하면 구분되어 있다.(생성시 패키지는 3개 이상경로를 만들어야 에러가 없다)

log4j, lombok를 이용하여 test환경을 구축해서 Junit test 진행

설치 순서 = JDK, STS, tomcat8, lombok, mybatis(jdbc), hikariCP(커넥션 풀) , log4j 까지.. 초기설정을 진행한다.

커넥션풀(CP) 설정하고 xml은 resource폴더로 가며 java는 java 폴더로 간다.

위에서 말했다시피 root-context는 MVC외의 내용을 포함하므로, 모든 연결작업은 root-context로 간다.

