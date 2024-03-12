# HTTP
## 요청 메시지
[RFC 2616 공식 스펙](https://datatracker.ietf.org/doc/html/rfc2616#section-5)
> Request-Line  
> *(( general-header  
> | request-header  
> | entity-header ) CRLF)  
> CRLF  
> [ message-body ]

- Request-Line : `Method SP Request-URI SP HTTP-Version CRLF`
  - Method : GET / POST / PUT / DELETE 등 HTTP METHOD를 말함
  - SP는 공백
  - Request-URI : `"*" | absoluteURI | abs_path | authority` 형태로 `/pub/WWW/TheProject.html`처럼 `/` 루트에서부터 절대 경로를 나타내며, `[?Query]`형태로 쿼리를 붙일 수 있다
  - HTTP-Version : HTTP 프로토콜 버전. `HTTP/1.1`, `HTTP/2`, `HTTP/3`이 있다. 
  - CRLF는 (CR(=carriage return) + LF(=Line Feed))
- general-header : Cache-Control, Connection, Date, Pragma 등
- request-header : Accept, Accept-Encoding, If-Modified-Since, User-Agent  등
- entity-header : Content-Type, Content-Encoding 등 데이터 압축같은 표현을 할 수 있다

## 응답 메시지
[RFC 2616 공식 스펙](https://datatracker.ietf.org/doc/html/rfc2616#section-6.1)
> Status-Line
> *(( general-header  
> | response-header  
> | entity-header ) CRLF)  
> CRLF
> [ message-body ]

- Status-Line : HTTP-Version SP Status-Code SP Reason-Phrase CRLF
  - HTTP-Version : HTTP 프로토콜 버전. `HTTP/1.1`, `HTTP/2`, `HTTP/3`이 있다. 
  - Status-Code : 요청의 `성공` 또는 `실패`를 나타낸다.
    - 1xx: Informational - 요청 처리 중 (거의 안씀)
    - 2xx: Success - 성공
    - 3xx: Redirection - 리디렉션
    - 4xx: Client Error - 클라이언트 요청 오류
    - 5xx: Server Error - 서버 내부 오류
  - Reason-Phrase : 상태 코드에 대한 간단한 텍스트 설명을 제공
- HTTP message body : 실제 전송할 데이터. HTML 문서, 이미지, 영상, JSON 등 byte로 표현할 수 있는 모든 데이터를 전송할 수 있다

## HTTP METHOD : 서버에게 수행해야 할 동작을 지정
### GET
- 서버에게 리소스 조회
### POST
- 서버에게 요청 내역 처리
