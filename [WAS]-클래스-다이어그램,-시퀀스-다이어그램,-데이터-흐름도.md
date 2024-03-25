# 클래스 다이어그램
```mermaid
classDiagram
    class WebServer {
        +$DEFAULT_PORT: 8080
        +$main()
    }
    
    class RequestHandler {
        -Socet connection
        -HttpRequest request
        -HttpResponse response
        +run()
        +handle(HttpProcessor processor)
        +findProcessor(String uri)
    }
    
    class HttpRequest {
        -HttpMethod method
        -HttpRequestUri requestURI
        -HttpVersion httpVersion
        -Map~String, String~ headers
        -Map~String, String~ parameter
        +getMethod() HttpMethod
        +getRequestURI() String
        +getHttpVersion() String
        +getHeader(String headerName) String
        +getParameter(String parameterName) String
        +getCoookie() List~Cookie~
    }

    class HttpResponse {
        -String contentType
        -String charset
        -String contentLength
        -String lastModified
        -String location
        -DataOutputStream dos
        +setHttpVersion(String httpversion)
        +setStatusCode(HttpStatus status)
        +setContentType(String contentType)
        +setCharset(String charset)
        +setContentLength(int contentLength)
        +setLastModified(LocalDataTime lastModified)
        +setLocation(String location)
        +setMessageBody(String stringMessage)
        +setMessageBody(String bytesMessageBody)
        +flush()
        +addCookie(Cookie cookie)
        +addCookies(List~Cookie~ cookies)
        -writeString(String string)
        -writeBytes(byte[] bytes)
    }
    
    class HttpRequestConverter {
        -int METHOD_INDEX
        -int URL_INDEX
        -int HTTP_VERSION_INDEX
        +convertToHttpRequest(Socket connection) HttpRequest
        +makeOneLine(Socket connection) String
        -calculateContentLength(String line) int
        -decode(String header) String
        +convert(String header) HttpRequest
        -splitRequestLine(String header)
        -getMethod(String[] requestLine) HttpMethod
        -getRequestURI(String[] requestLine) String
        -getHttpVersion(String[] requestLine) String
        -getHttpBody(String header) String
        -getFullUri(String[] requestLine) String
    }
    
    class HttpResponseConverter {
        +convertToHttpResponse(Socket connection) HttpResponse
    }
    
    class HttpRequestParser {
        <<enumeration>>
      REQUEST_LINE
      HEADERS
      QUERY_PARAMETER
      +parseRequestLine(String header) String
      +parseHeader(String header) Map~String, String~
      +parseParams(String header) Map~String, String~
    }
    
    class ResourceHandler {
        +RESOURCE_PATH
        +TEMPLATE_PATH
        +INDEX_HTML
        +Map~String, String~ FILE_EXTENSION_MAP
        +read() byte[]
        +readTemplate(String templateName) String
        +getExtension(String uri) String
    }
    
    class Database {
        -Map~String, User~ users
        +addUser(User user)
        +findUserById(String userId) Optional~User~
        +findAll() Collection~User~
        +clear()
    }
    
    class User {
        -String userId
        -String password
        -String name
        -String email
    }
    
    class LoginManager {
        +login(String id, String password) Optional~User~
    }
    
    class UriMapper {
        -$Map~String, HttpProcessor~ URI_MAP
        -$setUriMap()
        +getProcessor(String uri) Optional~HttpProcessor~
    }
    
    class SessionManager {
        -Map~String, SessionUser~ session
        +createSession()
        +enroll(String sessionId, User user)
        +getSession(String sessionId) Optional~SessionUser~
        +delete(String sessionId)
        +clear()
        +findSessionId(List~Cookie~ cookies, String sessionKey) String
        -cleanSessoinId(String sessionId) String
    }
    
    class HttpProcessor {
        <<abstract>>
        +$BASIC_HTTP_VERSION
        +$BASIC_CHAR_SET
        *process(HttpRequest request, HttpResponse response)
        +service(HttpRequest request, HttpResponse response)
        +getBytes(HttpRequest request) byte[]
        +responseHeader200(HttpResponse response, String contentType)
        +responseHeader302(HttpResponse response, String location)
        +responseMessage(HttpResponse response, byte[] resource)
        +responseMessage(HttpResponse response, StringBuilder builder)
        +getContentType(HttpRequest request) String
    }
    
    class StaticHtmlProcessor {
    }
    
    class DynamicHtmlProcessor {
        -StringBuilder htmlBuilder
        +readTemplate(String templateName) String
        +changeHtml(String start, String end, String dynamicTemplate)
        -createUserProfile(Stirng userId) String
    }
    
    class MemberSave {
    }
    
    class MemberLogin {
    }
    
    class MemberLogout {
    }
    
    class MemberList {
        -createUserList(Collection~User~ users) String
    }
    
    StaticHtmlProcessor ..|> HttpProcessor : Realization
    StaticHtmlProcessor <-- ResourceHandler : Association
    DynamicHtmlProcessor ..|> HttpProcessor : Realization
    MemberList --|> DynamicHtmlProcessor : Inheritance
    MemberList <-- Database : Association
    MemberList *-- SessionManager : Composition
    MemberSave --|> StaticHtmlProcessor : Inheritance
    MemberSave <-- Database : Association
    MemberLogin --|> StaticHtmlProcessor : Inheritance
    MemberLogin *-- LoginManager : Composition
    MemberLogin *-- SessionManager : Composition
    MemberLogout --|> StaticHtmlProcessor : Inheritance
    MemberLogout *-- SessionManager : Composition
    RequestHandler <-- HttpRequestConverter : Association
    HttpRequestConverter <-- HttpRequestParser : Association
    RequestHandler <-- HttpResponseConverter : Association
    RequestHandler *-- HttpRequest : Composition 
    RequestHandler *-- HttpResponse : Composition 
    RequestHandler <-- UriMapper : Association 
    RequestHandler <-- HttpProcessor : Association
    LoginManager <-- Database : Association
    Database -- User 
    WebServer <-- RequestHandler : Association
```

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