게시판중 세부항목에 대해 리스트에서 받아오는 값은 2가지

커맨드 객체와 @requestParam("이름") , @requestparam(value="name", required=false), @requestparam(value="age", defaultvalue="0") 

첫번째 이름만 정의하고 값을 받고, 두번째는 값을 안받을수도 있음. 세번째는 값을 받지 않았을때 기본 값

@RequestParam("seq") 을 다른방식으로 전달방법

=> @PathVariable 은 get방식의 전달할때 값의 이름을 정하지 않고 전달시 이용

ex)
@RequestMapping("/board_update{seq}")
public String board_updateForm(@PathVariable int seq, Model model){
	model.addAttribute("one", dao.onelistBoard(seq));	
	return "update_form";
}

타일즈를 설명하기 앞서 지난번 수업에서 했던 내용을 보자.

페이지 모듈화를 했었는데 레이아웃을 바꿔버렸다면? 그렇다면 페이지 마다 변경해야 한다.

그래서 템플릿이라는 것을 쓰면 한페이지를 변경시 나머지도 변경됨.(리엑트나엥귤러 등 다 이런형식으로 되어있다)

레스트폴 서비스 => 하나의 서버가 데이터덩어리가 되어있다. 클라이언트 프로그램

페이스북에서 시작함. 

타일즈를 쓰려면 spring container에서 view resolver 에서 형식을 재 선언해줘야 한다.

@Aspect(공통관심사항중 핵심관심사항실행하고싶을때)

@Around("execution(public * kosta.controller.*.*exe(..))")
=> 모든 public 중에서 kosta.controller 안에 모든 클래스 모든 메소드의 exe로 끝나는 함수들(..)=> 파라미터는 신경 쓰지않는다.

트랜젝션이란 => 비지니스 로직을 진행하는데 있어 로직에 대해 무결성을 지키기 위해 하나의 범위를 잡아 두는것(즉, 중간에 잘못되었을때, 롤백하며 끝까지 수행이 된다면 커밋을 할수 있게 범위를 잡아준다)

트랜젝션메소드는 서비스 메소드에서 처리한다.



https://www.comcbt.com/
http://www.gisafirst.com/board/n1/list.php?tq=1401345095&word=%BD%C7%B1%E2

정처기 따야지
