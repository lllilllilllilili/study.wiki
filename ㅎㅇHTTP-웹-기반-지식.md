HTTP 를 한번 정리하자.
# 인터넷 네트워크
## IP 프로토콜의 한계
- 비연결성 //받는쪽이 서비스 불능 상태
- 비신뢰성 // 순서
- 프로그램 구분// 같은 IP

위 문제를 해결하려면?

## TCP/UDP 
순서 제어 문제를 해결할 수 있다. 
### TCP 특징
- 연결지향
- 데이터 전달 보증 
- 순서 보장
- 신뢰할 수 있는 프로토콜
- 대부분이 TCP 사용

### TCP 3 way handshake
1. Client -> Server : SYN
2. Server -> Client : SYN+ACK 
3. Client -> Serve : ACK
*3번 ACK 시에 데이터를 보낼 수 있다. (논리적인 연결이다.) / 시간이 소요된다. 

TCP/IP 전송 제어, 순서 정보가 있기 때문에 중간에 패킷이 누실되어도 다시 전송해달라고 요청할 수 있다. 

### UDP 특징
- TCP 기능과 정반대
- IP 와 거의 같다. +PORT+체크섬 정도만 추가
- 애플리케이션에서 추가 작업 필요
- 보통 네트워크 구성이 TCP로 많이 되어 있기 때문에 최적화할때 UDP를 많이 쓰곤 한다. (언저리 느낌..?)
- HTTP 통신할 때 TCP/IP SYN/ACK 보내지 말아 보자 그래서 UDP를 최적화 용으로 많이 쓰는듯 하다. (유즈케이스 사례는 부족)

## PORT 
- 한번에 둘 이상 연결해야 한다면? 용도에 따른 패킷이 어떻게 구분할것인가? IP 만으로는 한계가 존재한다. 
- TCP/IP 패킷 헤더에는 출발지 PORT 목적지 PORT 가 존재한다. 
- 같은 IP 내에서 프로세스 구분을 수행한다. 
- 0~65535 할당 가능
- 0~1023 : 잘 알려진 포트, 사용하지 않는것이 좋음
- FTP - 20, 21 / TELNET - 23 / HTTP - 80 / HTTPS - 443

## DNS
- IP는 기억하기 어렵고 변경될 수 있다.
- 전화번호부, 도메인 명을 IP주소로 변환

## URL와 웹 브라우저 요청 흐름
URI = Uniform Resource Identifier
### URI vs URL vs URN
- URI는 로케이터(locator), 이름(name) 또는 둘다 추가로 분류될 수 있다. 자원을 식별한다. 
- URL = 리소스 위치
- URN = 리소스 이름 e.g) urn:isbn:8960777331 (어떤 책의 isbn URN) URN 이름만으로 실제 리소스를 찾을 수 있는 방법이 표편화 되지 않음
- 거의 URL을 사용한다. 

예제 (URL 분석)
- scheme://[userinfo@]host[:port][/path][?query][#fragment]
- 프로토콜 : 어떤 방식으로 자원에 접근할 것인가 약속 규칙
- http 80 포트, https 443 포트 그런데! 포트는 생략가능
- https는 http에 보안 추가
- host : 도메인명
- query : q=hello&hl=ko (query parameter, query string 으로 불림, 웹서버에 제공하는 파라미터, 문자형태)
- fragment : html 내부 북마크

## 웹브라우저 요청 흐름
- 요청을 처음에 보낼때 일반적으로 이렇게 된 형식이 많다. `GET /search?q=hello&hl=ko HTTP/1.1 HOST: www.google.com`
- 여기에 응답 메시지는 보통 이렇게 된 경우가 많다. `HTTP/1.1 200 OK Content-Type, Content-Length, <html> <body> ... </body> </html>` 
- 웹 브라우저가 HTTP 메시지 생성
- Socket 라이브러리를 통해 전달
- TCP/IP 패킷 생성, HTTP 메시지 포함 