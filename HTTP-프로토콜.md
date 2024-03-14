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
- general-header : 메시지 전체에 적용되는 정보. Cache-Control, Connection, Date, Pragma 등
- request-header : 요청 정보. Accept, Accept-Encoding, If-Modified-Since, User-Agent  등
- entity-header : 엔티티 바디 정보. Content-Type, Content-Encoding 등 데이터 압축같은 표현을 할 수 있다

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
- response-header : 캐시에 사용되는 Age, ETag 등을 지정할 수 있다
- entity-header : Content-Type, Content-Length, Last-Modified 등을 지정할 수 있다
- message body : 실제 전송할 데이터. HTML 문서, 이미지, 영상, JSON 등 byte로 표현할 수 있는 모든 데이터를 전송할 수 있다. [RFC 7230](https://datatracker.ietf.org/doc/html/rfc7230#section-2.1)에 따르면 마지막에 `CRLF`를 추가해야 한다.

- Date 날짜 형식([RFC 7231](https://datatracker.ietf.org/doc/html/rfc7231#section-7.1.1.1)) :
```java
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.TimeZone;

public class Main {
    public static void main(String[] args) {
        // 현재 날짜와 시간을 가져오기
        Date currentDate = new Date();

        // SimpleDateFormat을 사용하여 Date를 HTTP 날짜 형식으로 변환
        SimpleDateFormat dateFormat = new SimpleDateFormat("EEE, dd MMM yyyy HH:mm:ss z");
        dateFormat.setTimeZone(TimeZone.getTimeZone("GMT"));
        String formattedDate = dateFormat.format(currentDate);

        // HTTP 응답 헤더에 Date 부분 출력
        System.out.println("Date: " + formattedDate);
    }
}
```

## HTTP METHOD : 서버에게 수행해야 할 동작을 지정
### GET
- 리소스 조회
- 서버에 전달하고 싶은 데이터는 쿼리 파라미터로 전달
### POST
- 요청 내역 처리
- message body를 통해 서버로 요청 데이터를 전달
- 클라이언트는 리소스가 저장될 위치를 모른다
### PUT
- 리소스를 대체(덮어쓰기), 없으면 새로 생성
- 클라이언트가 리소스 위치를 알고, 그 위치로 요청
### PATCH
- 리소스 부분 변경
- 기존 리소스에 새로 추가하거나 리소스를 일부 변경
### DELETE
- 리소스 삭제

## HTTP METHOD 속성
- 안전 : 호출을 여러번 해도 리소스를 변경하지 않음
- 멱등 : 한 번 호출 할 때와 1만번 호출할 때와 결과가 같음 (`GET`, `PUT`, `DELETE`만 해당. `POST`는 멱등이 아님!)
- 캐시 가능 : 응답 결과 리소스를 캐시해서 사용해도 된다 (GET, POST, PATCH, HEAD만 가능. 실제로 GET, HEAD 정도만 캐시)

## HTTP METHOD로 서버에 데이터 전송하는 방법
### 쿼리 파라미터로 전송
- GET
### message body로 전송
- POST, PUT, PATCH
### 4가지 상황
- 정적 데이터 조회 : 쿼리 파라미터로 조회
- 동적 데이터 조회 : 쿼리 파라미터로 조회
- HTML Form으로 데이터 전송 : POST 전송 (GET 지원)
  - Content-Type: application/x-www-form-urlencoded (message body로 전송)
  - Content-Type: multipart/form-data; boundary=-----XXX (파일 업로드)
- HTTP API로 데이터 전송
  - Content-Type: application/json 주로 사용

