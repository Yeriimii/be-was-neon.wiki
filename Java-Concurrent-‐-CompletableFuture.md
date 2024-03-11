# CompletableFuture
- Java 8 Concurrency API 개선 사항으로 도입 되었습니다.
- concurrent 패키지에 있는 `CompletableFuture` 는 크게
  1. 비동기 작업을 구성
  2. 결합 및 실행
  3. 오류 처리
  
  세 가지 작업에 대한 50여가지 메서드를 이용해서 구현할 수 있습니다.
  이 위키는 몇가지 메서드에 대해서만 사용법을 알아보는 예시가 있습니다.
  
---

# 1. 비동기 작업 구성하기
## 람다를 이용해서 간단하게 Future 객체 만들기
### `runAsync(Runnable r)`
- 반환값이 없는 비동기 작업을 만들 때 사용합니다.
- `Runnable` 구현체를 람다로 전달할 수 있습니다.
- 두 번째 인자로 `Excutor`를 지정할 수 있습니다.
### `supplyAsync(Supplier s)`
- 반환값이 존재하는 비동기 작업을 만들 때 사용합니다.
- `Supplier` 구현체를 람다로 전달할 수 있습니다.
- 두 번째 인자로 `Excutor`를 지정할 수 있습니다.
### 사용 예시(`supplyAsync()`)
```java
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> "Hello");

// ...

assertEquals("Hello", future.get());
```
## 잠깐! Excutor가 뭐야?
- Executor는 Java에서 다중 스레드 및 비동기 작업을 관리하는 인터페이스입니다.
- 주로 java.util.concurrent 패키지에서 제공됩니다.
- 스레드 풀(thread pool)을 효과적으로 사용하고 스레드 생성 및 관리를 추상화하여 개발자가 간편하게 다양한 작업을 실행할 수 있도록 도와줍니다.

### Java에서 제공하는 인터페이스 Excutor의 구현체들 (ExecutorService를 생성하는 팩토리 메서드들)
- 사용 예시
  ```java
  ExecutorService executor = Executors.newFixedThreadPool(5); // 5개의 고정된 스레드 풀 생성
  ```
#### `Excutors.newFixedThreadPool`
  - 고정된 개수의 스레드를 가지는 스레드 풀을 생성합니다.
  - 이 스레드 풀은 작업 큐에 대기 중인 작업을 가용한 스레드에 할당하여 병렬로 실행할 수 있습니다.
  - 크기가 고정되어 있어서 스레드의 수가 고정되어 있기 때문에 스레드를 계속해서 생성하고 소멸시키는 비용이 들지 않습니다.
#### `Excutors.newCachedThreadPool`
  - 필요에 따라 스레드를 생성하고 재사용하는 스레드 풀을 생성합니다.
  - 스레드가 더 이상 필요하지 않으면 일정 시간 동안 유지된 후에 종료됩니다.
  - 작업 부하가 가변적일 때 유용하며, 쓰레드의 동적인 생성 및 소멸이 가능하므로 자원 사용을 효율적으로 할 수 있습니다.
#### `Excutors.newSingleThreadExecutor`
  - 하나의 스레드만 있는 스레드 풀을 생성합니다. 큐에 쌓인 작업을 하나씩 차례로 실행합니다.
  - 큐에 쌓인 작업을 하나씩 차례로 실행하므로 순차적으로 처리해야 하는 경우에 사용됩니다. 스레드를 사용한 작업을 직렬화하고 싶을 때 유용합니다.
#### `Excutors.newScheduledThreadPool`
  - 주기적인 작업을 예약할 수 있는 스레드 풀을 생성합니다.
  - 특정 시간에 작업을 실행하거나 주기적으로 반복 작업을 예약할 수 있습니다.
  - 예약된 작업을 지정된 시간에 실행하는 스케줄링이 필요한 경우에 사용됩니다.
#### `Excutors.newWorkStealingPool`
  - Work-Stealing 알고리즘을 사용하는 스레드 풀을 생성합니다.
  - 각 스레드는 자신의 큐뿐만 아니라 다른 스레드의 큐에서도 작업을 훔쳐와 실행할 수 있습니다.
  - 효율적인 작업 분배와 병렬성을 높일 수 있는 특징이 있습니다. 주로 CPU 집약적인 작업에 사용됩니다.

---

## 비동기 작업 콜백받기
### `thenApply(Function f)`, `thenAccept(Consumer c)`, `thenRun(Runnable r)`: 비동기적으로 작업들을 연결하기
- thenApply(): 반환 값을 받아서 다른 값을 반환 (Function)
- thenAccept(): 반환 값을 받아 처리하고 값을 반환하지 않음 (Consumer)
- thenRun(): 반환 값을 받지 않고 다른 작업을 실행함 (Runnable)
```java
CompletableFuture<String> completableFuture
  = CompletableFuture.supplyAsync(() -> "Hello");

CompletableFuture<String> future = completableFuture
  .thenApply(s -> s + " World");

assertEquals("Hello World", future.get());
```
- "Hello"를 생성하는 Future 객체를 계산한 다음에(thenApply) 계산 결과에 다른 Future 객체를 계산한다.
- 결과를 기다리는 부분은 암묵적으로 동기적으로 동적하기 때문에 다른 Future 객체에서 `get()`을 추가로 호출하지 않아도 결과를 넘겨 받는다.

### `thenApplyAsync()`: `thenApply()`와 똑같지만..
#### 1) 커스텀 ThreadPool을 지정해줘도 `thenApply()` 같이 후속 작업이 붙으면 새로운 스레드(ForkJoinPool의 스레드)가 처리한다.
#### 2) 명시적으로 `get()` 메서드를 호출해야 한다.
- 다음 Future 객체에서 결과를 받는 부분을 `get()` 메서드로 명시적으로 호출해야 한다
- 아래에 작성된 `handle()`, `thenCompose()`, `thenCombine()` 메서드도 `Async` suffix가 붙으면 동일하게 `get()` 메서드를 명시적으로 호출해줘야 한다. (값을 사용하는게 아니면 호출하지 않아도 된다.)
```java
CompletableFuture<String> completableFuture  
  = CompletableFuture.supplyAsync(() -> "Hello");

CompletableFuture<String> future = completableFuture
  .thenApplyAsync(s -> s + " World");

assertEquals("Hello World", future.get());
```
---
## 비동기 작업 조합하기: Future 객체 간의 계산 순서 정하기
### `thenCompose()`
```java
CompletableFuture<String> completableFuture 
  = CompletableFuture.supplyAsync(() -> "Hello")
    .thenCompose(s -> CompletableFuture.supplyAsync(() -> s + " World"));

assertEquals("Hello World", completableFuture.get());
```
- FutureA 객체와 FutureB를 `thenCompse()` 메서드 체인을 통해 계산들을 결합할 수 있다

### `thenApply()` vs `thenCompose()`의 차이점
- thenApply(): map과 비슷한 역할
  역할: thenApply() 메서드는 이전 단계의 결과를 가지고 비동기적으로 변환 작업을 수행합니다. 반환된 CompletableFuture는 **변환된 결과를 포함**하게 됩니다.
  ```java
  CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> "Hello")
    .thenApply(s -> s + " World")
    .thenApply(String::toUpperCase);
  ```
- thenCompose(): flatMap과 비슷한 역할
  역할: thenCompose() 메서드는 이전 단계의 결과를 가지고 비동기적으로 **다른 CompletableFuture를 생성하는 함수를 적용**합니다. 결과적으로 중첩된 CompletableFuture가 생성되는데, 이는 **펼쳐진(flattened) 형태**를 가지게 됩니다.
  ```java
  CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> "Hello")
    .thenCompose(s -> CompletableFuture.supplyAsync(() -> s + " World"))
    .thenCompose(String::toUpperCase);
  ```
- thenApply()는 결과를 변환하고, thenCompose()는 중첩된 CompletableFuture를 펼쳐서 새로운 계산을 수행합니다.

### `allOf()` : 여러 Future의 결과가 완료될 때까지 기다림
```java
CompletableFuture<String> future1  
  = CompletableFuture.supplyAsync(() -> "Hello");
CompletableFuture<String> future2  
  = CompletableFuture.supplyAsync(() -> "Beautiful");
CompletableFuture<String> future3  
  = CompletableFuture.supplyAsync(() -> "World");

CompletableFuture<Void> combinedFuture 
  = CompletableFuture.allOf(future1, future2, future3);

// ...

combinedFuture.get();

assertTrue(future1.isDone());
assertTrue(future2.isDone());
assertTrue(future3.isDone());
```
#### `allOf()`의 한계: 모든 Futures 의 결합된 결과를 반환하지 않는다.
- `allOf()`로 기다린 후 `get()`으로 결과를 가져와야 한다!
- 즉, 수동으로 각 Future 객체의 결과를 가져와야 한다.
- 다행히도(?) `join()` 메서드를 통해 가져오는 방법이 있다.
#### 정리
- thenCompose
  - 두 작업이 이어서 실행하도록 조합하며, **앞선 작업의 결과를 받아서 사용**할 수 있음
  - 함수형 인터페이스 Function을 파라미터로 받음
- thenCombine
  - **두 작업을 독립적으로 실행**하고, 둘 다 완료되었을 때 콜백을 실행함
  - 함수형 인터페이스 Function을 파라미터로 받음
- allOf
  - 여러 작업들을 동시에 실행하고, 모든 작업 결과에 콜백을 실행함 -> 여러 작업들을 한 번에 Block 할 때 유용
- anyOf
  - 여러 작업들 중에서 가장 빨리 끝난 하나의 결과에 콜백을 실행함 -> 하나라도 작업이 완료되고 후속 작업을 실행해야 할 때 유용

## 비동기로 작업한 결과 가져오는 방법 1
### `get()`: 결과를 기다리는 동안 스레드가 블록된다. (Checked 예외)
```java
public Future<String> calculateAsync() throws InterruptedException {
    CompletableFuture<String> completableFuture = new CompletableFuture<>();

    Executors.newCachedThreadPool().submit(() -> {
        Thread.sleep(500);
        completableFuture.complete("Hello");
        return null;
    });

    return completableFuture;
}
```
- `get()` 메서드는 Future 객체가 작업을 완료할 때까지 블록된 상태로 대기하고, 완료되는 순간 Future 객체가 반환한 값을 가져온다.
```java
Future<String> completableFuture = calculateAsync();

// ... 

String result = completableFuture.get(); // 여기서 블록된 상태로 대기.
assertEquals("Hello", result);
```
### `completedFuture(T param)`: 미리 만들어진 값을 가져다 쓰기
- 다른 Future 객체에서 **완료된 값**이나 **정적인 값**을 `CompletableFuture` 객체로 감싸야 할 때 사용한다.
- 이미 **완료된 값**으로 취급하기 때문에 `get()` 메서드가 블록되지 않고 결과를 바로 받아올 수도 있다.
  - `completedFuture()` 메서드는 작업이 완료된 Future 객체를 미리 만들어 놓는다고 이해 할 수도 있다.
```java
Future<String> completableFuture = 
  CompletableFuture.completedFuture("Hello");

// ...

String result = completableFuture.get();
assertEquals("Hello", result);
```

## 비동기로 작업한 결과 가져오는 방법 2
### `join()`: 결과를 기다리는 동안 스레드가 블록된다. 여러 Future 객체의 결과 가져올 때 사용할 수 있다. (Unchecked 예외)
```java
String combined = Stream.of(future1, future2, future3)
  .map(CompletableFuture::join)
  .collect(Collectors.joining(" "));

assertEquals("Hello Beautiful World", combined);
```
- `join()` 메서드는 Future가 정상적으로 완료되지 않는 경우 **확인되지 않은 예외**를 발생시킨다.
- `get()` 메서드처럼 스레드가 실행될 때 블록된다. 하지만, `InterruptedException`은 발생하지 않기 때문에 `get()` 메서드보다 예외 처리 부분에서 **보다 간결하게** 처리 할 수 있다. (특정 시간 내에 작업 완료를 못했다고`TimeoutException`도 발생하지 않는다) (편하다)
- 참고로 `get()` 메서드는 작업이 완료되지 않은 상태에서 호출하면 `InterruptedException` 예외와 `ExcutionException` 예외 2개가 발생해서 예외 처리가 귀찮아 질 수 있다. 특히, 특정 시간 내에 완료가 안되면 `TimeoutException`도 발생한다. (귀찮아진다)
---
## 비동기 작업 중 발생한 예외 처리를 하는 방법
### 방법 1: `handle()`, `handleAsync()`
- Future 객체의 코드 블럭에 직접 작성하는 방법 (특수한 경우에 사용)
- Future 객체 내부에 예외 처리 코드를 직접 입력할 수 있다.
- 단점으로 Future 객체가 무슨 일을 하는지 알아보기가 힘들어진다.
```java
String name = null;

// ...

CompletableFuture<String> completableFuture  
  =  CompletableFuture.supplyAsync(() -> {
      if (name == null) {
          throw new RuntimeException("Computation error!");
      }
      return "Hello, " + name;
  }).handle((s, t) -> s != null ? s : "Hello, Stranger!");

assertEquals("Hello, Stranger!", completableFuture.get());
```
### 방법 2: 
#### `completeExceptionally(new Exception(...))`, `exceptionally(Function<Exception, ?> ...)`
- 별도의 Exception을 전달하는 방법
- `exceptionally()`: Functional 인터페이스를 전달해서 예외 처리
- `completeExceptionally()`: Exception 자체를 전달해서 예외 처리
- 장점으로 비동기 Future 객체가 무슨 일을 하는지 명확해진다. 이 방법을 사용하자.
```java
CompletableFuture<String> completableFuture = new CompletableFuture<>();

// ...

completableFuture.completeExceptionally(
  new RuntimeException("Calculation failed!"));

// ...

completableFuture.get(); // ExecutionException
```
---
## TimeOut 사용하기
-  지정된 시간이 지나도 작업이 완료되지 않으면 `TimeoutException`이 발생한다.
### `orTimeout()`: 기본값을 설정할 수 없다
```java
CompletableFuture.supplyAsync(() -> {
    ...
}).orTimeout(3, TimeUnit.SECONDS);
```
### `completeOnTimeout()`: 기본값을 설정할 수 있다
```java
CompletableFuture.supplyAsync(() -> {
    ...
}).completeOnTimeout(DEFAULT_VALUE, 3, TimeUnit.SECONDS);
```




#### 참고자료
- https://recordsoflife.tistory.com/1469 
- https://mangkyu.tistory.com/263
- https://wbluke.tistory.com/50
- https://umanking.github.io/2020/10/15/java-completable-future/#google_vignette
- https://stackoverflow.com/questions/43019126/completablefuture-thenapply-vs-thencompose
- https://umanking.github.io/2020/10/15/java-completable-future/#google_vignette