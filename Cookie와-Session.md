# Cookie
## 쿠키란?
- `서버`가 `사용자`의 웹 브라우저에 전송하는 작은 데이터 조각
- 브라우저는 데이터 조각을 저장해 놓았다 동일한 서버에 재요청 시 저장된 데이터를 함께 전송
- 따라서 쿠키는 두 요청이 동일한 브라우저에서 들어왔는지 확인할 때 사용된다.
- 이를 이용하면 `stateless`의 HTTP 프로토콜을 단점을 보완할 수 있다. (상태를 기억할 수 있다)

## 쿠키를 사용하는 세 가지 목적
- 세션 관리: 서버에 저장할 `로그인`, `장바구니`, `게임 스코어` 등의 정보 관리
- 개인화: 사용자가 선호하는 테마 등의 세팅
- 트래킹: 사용자의 행동을 기록하고 분석

### 주의사항
- 쿠키는 클라이언트에 저장되기 때문에 정보 유출에 취약하다. 조작도 될 수 있기 때문에 민감한 정보를 쿠키에 입력하면 안된다.
- 모든 요청마다 쿠키를 전송하기 때문에 성능이 떨어질 수 있다
- 쿠키의 용량 제한을 해결하려면 Modern APIs의 종류인 [웹 스토리지 API](https://developer.mozilla.org/ko/docs/Web/API/Web_Storage_API)와 [IndexedDB](https://developer.mozilla.org/ko/docs/Web/API/IndexedDB_API)를 이용하면 된다.

## 쿠키를 만드는 방법
- `서버`가 응답 헤더에 `Set-Cookie` 헤더를 전송하면 `클라이언트의 브라우저`가 저장한다.
- Set-Cookie 헤더 설정 시 만료일 또는 지속시간(`Max-Age`, `Expires`)을 명시할 수 있다.
  - 만료된 쿠키는 브라우저가 더이상 요청에 보내지 않는다.
- Set-Cookie 헤더 설정 시 특정 도메인(`Domain`) 또는 경로 제한(`Path`)을 설정할 수 있다.

### 응답 헤더에 `Set-Cookie` 입력
- 입력 예시: `Set-Cookie: <cookie-name>=<cookie-value>`
  - cookie-name과 cookie-value 부분은 필수 입력 값이다.
- 서버의 응답 헤더 예시
   ```
   HTTP/1.0 200 OK
   Content-type: text/html
   Set-Cookie: yummy_cookie=choco
   Set-Cookie: tasty_cookie=strawberry

   [page content]
   ```


### 쿠키 속성 지정하기
- 쿠키를 만들 때, 쿠키와 함께 속성(attribute)을 지정할 수 있다.
- 쿠키 속성 지정 예시
  ```
  Set-Cookie: id=a3fWa; Expires=Wed, 21 Oct 2015 07:28:00 GMT; Secure; HttpOnly
  ```

#### (라이프사이클) Max-Age, Expires
- `Max-Age=1200`: 초 단위로 쿠키의 생명주기를 설정한다. `0` 또는 `음수`를 지정하면 즉시 만료된다.
- `Expires=Wed, 13 Jan 2021 22:23:01 GMT`: `Wed, 13 Jan 2021 22:23:01 GMT`가 되는 시점에 만료가 된다.

#### (스코프) Domain, Path
- `Domain=mozila.org` : `developer.mozilla.org` 같은 서브 도메인에 요청을 보낼 때도 사용한다.
- `Path=/docs`: 1) /docs, 2)/docs/web, 3) /docs/web/http 같은 경로에 모두 매치된다. `Path=/`는 모든 경로에 매치된다.

#### (보안) Secure, HttpOnly
- `Secure`: HTTPS 프로토콜 상에서 암호화된 요청일 때만 전송된다.
  - 하지만 `Secure` 속성을 지정해도 민감한 정보는 절대 쿠키에 저장하면 안된다.
  - `http:` 같은 안전하지 않은 사이트에선 쿠키에 `Secure` 설정을 할 수 없다.
- `HttpOnly`: JavaScript에서 쿠키에 접근을 방지할 때 사용한다.
  - 이 속성이 있는 쿠키에 JavaScript의 `Document.cookie` API로 접근할 수 없다.
  - Cross-site 스크립팅 공격 방지를 위해 사용된다.

## 서드파티 쿠키
- 쿠키는 도메인을 갖는다.
- 현재 페이지의 도메인과 쿠키의 도메인이 동일하면, 그 쿠키를 `퍼스트파티 쿠키`라고 불린다.
- 만약 도메인이 다르면, `서드파티 쿠키`라고 불린다.
- `퍼스트파티 쿠키`는 해당 쿠키를 설정한 서버에만 전송된다.
- `서드파티 쿠키`는 광고 배너같은 컴포넌트를 통해 다른 도메인에도 전송된다. (광고 회사에 전송)
  - 서드파티 쿠키를 통해 여러 웹 사이트를 돌아다니는 사용자의 행동을 트래킹 할 수 있다.
  - 특정 국가들은 쿠키에 관한 법률도 갖고 있다. (위키피디아 참조)

# Session
