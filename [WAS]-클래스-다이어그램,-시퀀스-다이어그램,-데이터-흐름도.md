# 시퀀스 다이어그램
```mermaid
sequenceDiagram
    actor client
    client->>WebServer: 1. GET 요청: '/index.html'
    activate WebServer
    WebServer->>WebServer: 2. accept --> Socket(connection) 생성 
    deactivate WebServer
    WebServer->>RequestHandler: 3. Socket(connection) 전달
    activate RequestHandler
    RequestHandler->>RequestHandler: 4. HttpConverter --> `HttpRequest`, `HttpResponse` 변환
    RequestHandler->>UriMapper: 5. `HttpRequest`를 처리할 수 있는 `Processor` 전달 요청
    activate UriMapper
    UriMapper-->>RequestHandler: 6. `Processor` 반환 (HttpRequest, HttpResponse 처리)
    deactivate UriMapper
    RequestHandler->>HtmlProcessor: 7. `Processor` 로직 실행 (없으면 404 Not Found)
    activate HtmlProcessor
    HtmlProcessor->>ResourceHandler: 8. 정적 리소스 파일 변환 요청
    activate ResourceHandler
    ResourceHandler-->>HtmlProcessor: 9. byte array 반환
    deactivate ResourceHandler
    HtmlProcessor-->>client: 10. `HttpResponse` 응답
    deactivate HtmlProcessor
    deactivate RequestHandler
    activate client
    client-->>client: 11. 화면 구성
    deactivate client
```

# 데이터 흐름도
<img width="1428" alt="WAS-DFD" src="https://github.com/Yeriimii/be-was-neon/assets/87357932/3fe8a673-701c-4eda-a51f-3757b0793876">

## 데이터 흐름 순서
1. `Browser` 로부터 HTTP Request 전달 (URL: `localhost:8080/` 등)
1. `WebServer`의 `Listening Socket` 이 수락하고, Socket 으로 변경
1. `RequestHander` 가 `Socket`의 InputStream과 OutputStream을 각각 `HttpRequestConverter`, `HttpResponseConverter`를 이용해서 `HttpRequest`, `HttpResponse`로 분리
1. `RequestHandler` 가 `UriMapper`를 통해 해당 `HttpRequest`를 처리할 수 있는 `HtmlProcessor`를 찾음
1. `RequestHandler`가 `HtmlProcessor`에게 처리하라고 시킴
1. `HtmlProcessor`는 `ResourceHandler`, `LoginManager`, `SessionManager` 등을 이용해 `HttpRequest`에 따른 적절한 응답을 `HttpResponse`에게 전달
1. `HttpResponse`는 `DataOutputStream`을 이용해 `Socket`에 응답 메시지 작성
1. `Socket`은 `Browser`에게 전달되어 화면 표시


[데이터 흐름도 보기](https://lucid.app/lucidchart/79cc7f77-fe65-4ebf-84d7-7cbf055d0f47/edit?viewport_loc=606%2C-575%2C2244%2C1101%2C0_0&invitationId=inv_8af461e9-a5e4-4880-a3ef-15ad90276e7f)