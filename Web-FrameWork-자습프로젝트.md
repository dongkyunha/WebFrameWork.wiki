MVC 모델에 쓰이는

MODEL중

DTO, DAO, VO 정리

DTO = data transfer object, DAO = data access object, VO = value object 로 나뉜다.

비슷한 DTO와 VO를 구분하자.

-DTO와 VO의 공통점은 넣어진 데이터를 getter를 통해 사용하므로 주 목적은 같지만 DTO의 경우는 가변의 성격을 가진 클래스이며(setter 활용). 그에반해 VO는 불변의 성격을 가졌기에 차이점이 있다.