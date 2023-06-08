Welcome to the be-java-cafe-max wiki!

- HTTP는 STATELESS이다. == 기본적으로 상태를 유지하지 않는다.
- HTTP에서는 로그인 **상태**를 유지하기 위해 세션과 쿠키를 사용한다.
- '중요 정보는 서버에서 관리하며... 정보에 접근할 추리불가능하고 중복이 되지않는 키(세션)를 이용해 서버와 클라이언트를 연결하도록 한다.' 
https://catsbi.oopy.io/0c27061c-204c-4fbf-acfd-418bdc855fd8 (이 블로그에서는 '쿠키 로그인'과 '세션 로그인'부터 나오지만 미션 요구사항에 따라 'Http Session 로그인'부터 바로 할 수 있다)
- JAVA SERVLET 클래스에서는 세션 관리자 역할을 하는 Http Session 객체를 제공하므로 이것을 이용해서 세션 생성 조회 삭제와 쿠키 생성을 편리하게 할 수 있다. 
- HttpServletRequest는 HTTP request 메세지를 개발자가 편하게 파싱할 수 있도록 도와주는 인터페이스이다. + HttpSession은 request로 부터 들어온 Session을 컨트롤 할 수 있는 인터페이스 이다. https://myeongdev.tistory.com/44
- 컨트롤러에서 로그인/로그아웃은 @PostMapping이다(Post 개념에 대해 복습 필요)
- 'Session 메소드들' https://enai.tistory.com/29
> HttpSession session = request.getSession(); <br>
> HttpSession session = request.getSession(true); <br>
> HttpSession session = request.getSession(false); <br>
> setAttribute(String name, Object value) <br>
> session.setAttribute(이름, 값) <br>
> getAttribute(String name) : 에 해당하는 세션을 반환하는데 자료형이 Object라서 형변환 필요 <br>
> String value = (String)session.getAttribute("name"); <br>
> removeAttribute(String name) : 이름으로 식별된 세션을 삭제 <br>
> invalidate() : 모든 세션을 한방에 삭제 <br>
> 세션 유지 시간 기본 30분 -> 설정 <session-config><session-timeout>30</session-timeout></session-config>

<6월 8일>
- @WebServlet 어노테이션: Spring MVC는 서블릿이 발전된 형태이다. (유튜브 강의 영상에서 보고 검색) https://byungmin.tistory.com/63
- HttpSession.setAttribute(String, Object): 왼쪽은 세션 이름, 오른쪽은 아무거나(진짜 아무거나 -> 아무 조건이 없음)
