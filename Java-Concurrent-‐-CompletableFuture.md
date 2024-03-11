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
#### `runAsync(Runnable r)`
- 반환값이 없는 비동기 작업을 만들 때 사용합니다.
- `Runnable` 구현체를 람다로 전달할 수 있습니다.
- 두 번째 인자로 `Excutor`를 지정할 수 있습니다.
#### `supplyAsync(Supplier s)`
- 반환값이 존재하는 비동기 작업을 만들 때 사용합니다.
- `Supplier` 구현체를 람다로 전달할 수 있습니다.
- 두 번째 인자로 `Excutor`를 지정할 수 있습니다.
#### 사용 예시(`supplyAsync()`)
```java
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> "Hello");

// ...

assertEquals("Hello", future.get());
```
## 잠깐! Excutor가 뭐야?
- Executor는 Java에서 다중 스레드 및 비동기 작업을 관리하는 인터페이스입니다.
- 주로 java.util.concurrent 패키지에서 제공됩니다.
- 스레드 풀(thread pool)을 효과적으로 사용하고 스레드 생성 및 관리를 추상화하여 개발자가 간편하게 다양한 작업을 실행할 수 있도록 도와줍니다.

## Java에서 제공하는 인터페이스 Excutor의 구현체들 (ExecutorService를 생성하는 팩토리 메서드들)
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

# 2. 비동기 작업들 결합하기
## 2-1. 비동기 작업 콜백받기: 비동기적으로 작업들(Future들)을 연결하기
### `thenApply(Function f)`
- `이전 작업`의 반환 값을 `다음 작업`에서 처리하고, 다른 값을 반환합니다. (함수형 인터페이스 Function을 전달)
### `thenAccept(Consumer c)`
- `이전 작업`의 반환 값을 `다음 작업`에서 처리하고, 값을 반환하지 않습니다. (함수형 인터페이스 Consumer을 전달)
### `thenRun(Runnable r)`
- `이전 작업`에서 반환 값을 받지 않고, `다음 작업`에서 다른 작업을 실행합니다. (함수형 인터페이스 Runnable을 전달)
### 사용 예시 (`thenApply()`)
```java
CompletableFuture<String> completableFuture = CompletableFuture.supplyAsync(() -> "Hello");

CompletableFuture<String> future = completableFuture.thenApply(s -> s + " World"); // Function<String, String>

assertEquals("Hello World", future.get());
```
#### 코드 설명
- line 1: "Hello"를 생성하는 Future 객체를 계산한 다음에(thenApply) 계산 결과에 다른 Future 객체를 계산한다.
- line 3: 결과를 기다리는 부분은 암묵적으로 동기적으로 동작하기 때문에 `다음 작업`에 해당하는 Future 객체에서 `get()`을 추가로 호출하지 않아도 `이전 작업`의 결과를 넘겨 받는다.

### 접미사로 `~Async()`가 붙은 메서드들 (ex. `thenApplyAsync()`)
- 1) 커스텀 ThreadPool을 지정해줘도 `thenApply()` 같이 후속 작업이 붙으면 새로운 스레드(`ForkJoinPool`의 스레드)가 처리합니다.
- 2) 명시적으로 `get()` 메서드를 호출해야 합니다.
  - `다음 작업`에 해당하는 Future 객체에서 `이전 작업`의 결과를 받으려면 `get()` 메서드를 명시적으로 호출해야 합니다.
- 1), 2) 내용은 위키 글 하단에 작성된 `handle()`, `thenCompose()`, `thenCombine()` 메서드에 대해서도 `~Async` 접미사가 붙으면 동일하게 적용됩니다.

### 사용 예시(~Async()가 붙은 메서드: `ForkJoinPool`의 스레드가 처리)
```java
// `이전 작업`에서 excutor 지정. 해당 작업은 excutor의 스레드 풀에서 어느 한 스레드에서 처리 된다. 
CompletableFuture<String> completableFuture = CompletableFuture.supplyAsync(() -> "Hello", excutor);

// 하지만 `다음 작업`은 excutor의 스레드 풀에 있는 스레드에서 처리하지 않고 `ForkJoinPool`의 스레드에서 처리된다. 
CompletableFuture<String> future = completableFuture.thenApplyAsync(s -> s + " World", excutor);

assertEquals("Hello World", future.get());
```

---

## 2-2. 비동기 작업 결합하기 (비동기 작업 간의 계산 순서 정하기)
### `thenCompose()`
- `이전 작업` = A
- `다음 작업` = B
- `A.thenCompse(B)` 처럼 메서드 체인을 통해 `이전 작업 A`의 계산 결과를 `다음 작업 B`가 이어받아 비동기로 처리할 수 있습니다.
- 단, `다음 작업 B`는 새로운 CompletableStage 형태로 전달해야 합니다. (람다를 이용)

#### 사용 예시
```java
CompletableFuture<String> completableFuture = CompletableFuture.supplyAsync(() -> "Hello")
        .thenCompose(s -> CompletableFuture.supplyAsync(() -> s + " World"));

assertEquals("Hello World", completableFuture.get());
```

### `thenApply()` vs `thenCompose()`의 차이점
- `thenApply()`는 결과를 변환하고, `thenCompose()`는 중첩된 CompletableFuture를 **펼쳐서** 새로운 계산을 수행합니다.
- `thenApply()`: Stream API에서 `.map()`과 비슷한 역할을 하는 것으로 비유할 수 있습니다.
  역할: thenApply() 메서드는 이전 단계의 결과를 가지고 비동기적으로 변환 작업을 수행합니다. 반환된 CompletableFuture는 **변환된 결과를 포함**하게 됩니다.
  ```java
  CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> "Hello")
          .thenApply(s -> s + " World")
          .thenApply(String::toUpperCase);
  ```
- `thenCompose()`: Stream API에서 `.flatMap()`과 비슷한 역할을 하는 것으로 비유할 수 있습니다.
  역할: thenCompose() 메서드는 이전 단계의 결과를 가지고 비동기적으로 **다른 CompletableFuture를 생성하는 함수를 적용**합니다. 결과적으로 중첩된 CompletableFuture가 생성되는데, 이는 **펼쳐진(flattened) 형태**를 가지게 됩니다.
  ```java
  CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> "Hello")
          .thenCompose(s -> CompletableFuture.supplyAsync(() -> s + " World"))
          .thenCompose(String::toUpperCase);
  ```

### `allOf()`
- 여러 비동기 작업들의 결과가 완료될 때까지 블록된 상태로 기다렸다 결과를 취합합니다.

#### 사용 예시(`allOf()`)
```java
CompletableFuture<String> future1 = CompletableFuture.supplyAsync(() -> "Hello");
CompletableFuture<String> future2 = CompletableFuture.supplyAsync(() -> "Beautiful");
CompletableFuture<String> future3 = CompletableFuture.supplyAsync(() -> "World");

// 여러 비동기 작업들을 하나로 묶는다.
CompletableFuture<Void> combinedFuture = CompletableFuture.allOf(future1, future2, future3);

// ...

combinedFuture.get();

assertTrue(future1.isDone());
assertTrue(future2.isDone());
assertTrue(future3.isDone());
```
- `allOf()`의 한계: 모든 비동기 작업들의 결합된 결과를 반환하지 않습니다. 즉, **수동으로** 각 비동기 작업들의 결과를 `get()` 메서드 호출로 가져와야 합니다.
- 다행히도(?) 아래에서 설명할 `join()` 메서드를 통해 가져오는 방법이 있습니다.

#### 비동기 작업 결합하는 메서드들 정리
- `thenCompose()`
  - 두 작업이 이어서 실행하도록 조합하며, **앞선 작업의 결과를 받아서 사용**할 수 있습니다.
  - 함수형 인터페이스 Function을 파라미터로 받습니다.
- `thenCombine()`
  - **두 작업을 독립적으로 실행**하고, 둘 다 완료되었을 때 콜백을 실행합니다.
  - 함수형 인터페이스 Function을 파라미터로 받습니다.
- `allOf()`
  - 여러 작업들을 동시에 실행하고, 모든 작업 결과에 콜백을 실행합니다.
  - 여러 작업들을 한 번에 Block 할 때 유용합니다.
- `anyOf()`
  - 여러 작업들 중에서 가장 빨리 끝난 하나의 결과에 콜백을 실행합니다. 
  - 하나라도 작업이 완료되고 끝난 작업마다 바로 후속 작업을 실행해야 할 때 유용합니다.

## 2-3. 비동기 작업 실행하기
### `complete()`
- 비동기 작업을 완료 상태로 만듭니다. 작업이 완료될 때까지 스레드가 블록됩니다.
- 작업이 완료되고나서 값을 가져오기 위해선 실행시킨 비동기 작업에 `whenComplete()` 메서드를 사용해야 합니다.

```java
public Future<String> calculateAsync() throws InterruptedException {
    CompletableFuture<String> completableFuture = new CompletableFuture<>();

    Executors.newCachedThreadPool().submit(() -> {
        Thread.sleep(500);
        completableFuture.complete("Hello"); // 비동기 작업인 completableFuture 를 완료 상태가 될 때 까지 기다림. 값을 가져오려면 whenComplete()를 사용.
        return null;
    });

    return completableFuture;
}
```
### `completeAsync()`
- 비동기 작업의 스레드를 블록하지 않고 비동기적으로 완료시킵니다.
- `complete()` 메서드와 마찬가지로 작업이 완료되면 값을 가져오는 `whenComplete()` 메서드로 값을 가져올 수 있습니다.

#### 코드 예시
```java
public class CompletableFutureAsyncExample {
    public static void main(String[] args) {
        // ExecutorService를 생성하여 CompletableFuture에 사용
        ExecutorService executorService = Executors.newFixedThreadPool(5);

        // CompletableFuture를 생성하고 ExecutorService를 사용하여 작업을 비동기적으로 완료
        CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
            // 오랜 시간이 걸리는 작업이라 가정
            try {
                Thread.sleep(3000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            return "비동기 작업 결과";
        }, executorService);

        // CompletableFuture의 완료를 기다리지 않고 다른 작업 수행 가능

        // CompletableFuture가 완료되면 결과를 출력
        future.whenComplete((value, exception) -> {
            if (exception == null) {
                System.out.println("완료된 값: " + value);
            } else {
                System.err.println("예외 발생: " + exception.getMessage());
            }
        });

        // ExecutorService 종료
        executorService.shutdown();
    }
}
```



## 2-4. 비동기 작업의 결과 가져오기
### `get()`
- 비동기 작업을 실행하고, 작업이 완료될 때까지 스레드가 블록된 상태로 대기하고, 완료되는 순간 비동기 작업이 반환한 값을 가져옵니다.
- Checked 예외를 던집니다. 반드시 Checked 예외를 처리 해야합니다. (그래서 필요할 때가 아니면 일반적으로 `.join()`을 사용합니다.)
  - 작업이 완료되기 전에 호출하면 `Checked 예외`인 `InterruptedException` 예외와 `ExcutionException` 예외 2개가 발생합니다.
  - 지정한 시간 안에 작업이 완료되지 않으면 `Checked 예외`인 `TimeoutException` 예외가 발생합니다.

#### 코드 예시 (`get()`)
```java
Future<String> completableFuture = calculateAsync();

// ... 

String result = completableFuture.get(); // 여기서 블록된 상태로 대기.
assertEquals("Hello", result);
```

### `join()`
- 결과를 기다리는 동안 스레드가 블록됩니다.
- `Unchecked 예외`를 던지기 때문에 아래에 설명할 `get()`과 달리 예외처리를 하지 않아도 된다는 장점이 있습니다.
- Stream API에서 `.map()`에 전달하여 여러 비동기 작업의 결과들을 가져올 때 사용할 수 있습니다.

#### 코드 예시 (`join()`)
```java
String combined = Stream.of(future1, future2, future3)
        .map(CompletableFuture::join) // 여러 비동기 작업들을 실행합니다.
        .collect(Collectors.joining(" "));

assertEquals("Hello Beautiful World", combined);
```
- `join()` 메서드는 비동기 작업이 정상적으로 완료되지 않는 경우 **Unchecked 예외**를 발생시킵니다.
- `get()` 메서드처럼 스레드가 실행될 때 블록됩니다.
- 하지만, `InterruptedException`은 발생하지 않기 때문에 `get()` 메서드보다 예외 처리 부분에서 **보다 간결하게** 처리 할 수 있습니다.
- 또한, 특정 시간 내에 작업 완료를 못했다고`TimeoutException`도 발생하지 않습니다

### `completedFuture(T param)`
- 다른 비동기 작업에서 **완료된 값**이나 **정적인 값**을 다시 `CompletableFuture` 객체로 감싸야 할 때 사용합니다.
- 이미 **완료된 값**으로 취급하기 때문에 `get()` 메서드가 블록되지 않고 결과를 바로 받아올 수 있게 됩니다.
  - `completedFuture()` 메서드는 작업이 완료된 Future 객체를 미리 만들어 놓는다고 이해 할 수도 있습니다.

#### 코드 예시 (`completedFuture(T param)`)
```java
Future<String> completableFuture = CompletableFuture.completedFuture("Hello");  // "Hello"를 Future 객체로 만들기 위해 감싼다.

// ...

String result = completableFuture.get(); // 이미 완료된 값이기 때문에 블록이 되지 않고 바로 가져온다.
assertEquals("Hello", result);
```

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