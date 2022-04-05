# 비동기 요청을 통한 데이터 연동

* fetch API: https://ko.javascript.info/fetch

# 장바구니 토글 기능

* 이벤트 위임: https://ko.javascript.info/event-delegation

# 장바구니 총 가격 합산 기능

* reduce: https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce

# Web Storage API를 사용한 장바구니 데이터 저장 기능

* HTTP 쿠키: https://developer.mozilla.org/ko/docs/Web/HTTP/Cookies
* Web Storage API: https://developer.mozilla.org/ko/docs/Web/API/Web_Storage_API
* localStorage와 sessionStorage: https://ko.javascript.info/localstorage



|                              | `cookie`                                                     | `localStorage`      | `sessionStorage`      |
| ---------------------------- | ------------------------------------------------------------ | ------------------- | --------------------- |
| 생성자                       | 클라이언트 또는 서버<br />서버는 `Set-Cookie` 헤더를 사용해 클라이언트로 쿠키를 보낼 수 있음 | 클라이언트          | 클라이언트            |
| 만료                         | 수동으로 설정                                                | 영구적              | 탭을 닫을 때          |
| **브라우저 세션 지속 여부** | 만료 설정 여부에 따라 다름                                   | O                   | X                     |
| **HTTP 요청 시  서버 전송 여부** | O<br />쿠키는 `Cookie` 헤더를 통해 자동 전송됨               | X                   | X                     |
| 용량 (도메인당)              | 4kb                                                          | ~5MB                 | ~5MB                   |
| 유효 Scope                   | 모든 윈도우                                                  | 모든 윈도우         | 같은 탭               |
| 접근 방법                    | document.cookie                                              | window.localStorage | window.sessionStorage |
