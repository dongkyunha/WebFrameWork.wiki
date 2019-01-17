모델 2 MVC에 대해

진행하고있는 코드 내용

.jsp에서 값을 던지면 -> servlet에서 doPost로 받아 service로 이동.

-> service에서 로직을 처리하되 DB관련된 값은 DAO로 이동

-> DAO에서 기본적으로 DTO 선언되어 있으며, 메소드에서 객체가 필요하면 DTO객체를 이용. getParameter로 받아서 Mapper로 이동
반대로 값만 필요할경우 service에서 던진 값만 가지고 DAO로 와서 값을가지고 Mapper로 이동

-> Mapper에서 xml파일과 맵핑되어 있는 sql문으로 이동

-> xml에서 sql쿼리 진행후 값을 반환.

-> 이후 역순으로 돌아온다.

-> 돌아온후 session과 request의 선택은 개발자가 선택한다. 

-> 돌아온값으로 jsp에서 값을 보여준다.