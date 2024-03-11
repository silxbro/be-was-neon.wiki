## 1. 자바 스레드(Thread)
- 프로그램 실행단위이며, 멀티스레드 프로그래밍을 구현하는 데 사용
- 프로세스 내에서 독립적으로 실행되며, 각각의 스레드는 코드의 일부분을 실행
- 여러 스레드가 동시에 실행되면 프로그램은 병렬적으로 작업 수행
- 스레드를 직접 다루기 때문에 개발자가 직접 동기화 및 스레드 간 통신을 관리
- 스레드를 생성하고 관리하는데 있어서 상대적으로 낮은 수준의 API 제공
- **java.lang.Thread** 클래스 사용
    - 스레드 생성 : Thread 클래스의 인스턴스를 생성하여 새로운 스레드를 만들 수 있다.
    - 스레드 시작 : `start`() 메서드 호출하면 스레드가 준비 상태로 전환된 후, JVM에 의해 스케줄링되어 실행된다.
    - 스레드 실행 : 스레드가 실행 중일 때 `run`() 메서드가 호출되며, run() 메서드에는 스레드가 실행할 코드를 정의한다.
    - 스레드 종료 : run() 메서드가 종료되면 스레드의 실행이 종료되며, 종료된 스레드는 다시 시작할 수 없다.

## 2. Concurrent 패키지
- 멀티스레드 환경에서 안전하고 효율적인 프로그래밍을 위한 도구를 제공
- java.util.concurrent 패키지에는 스레드 풀, 동시성 컬렉션, 동기화 기법 등의 클래스와 인터페이스가 포함
- 스레드를 직접 다루는 것보다 더 높은 수준의 추상화를 제공하여 스레드 간의 동기화와 작업 처리를 보다 쉽게 만들어줌
- Executor, ExecutorService, Future, Lock 등의 인터페이스와 클래스를 통해 스레드 관리와 작업 처리를 추상화 및 단순화
- Concurrent 패키지는 멀티코어 프로세서에서의 병렬 처리를 지원하며, 동시성 문제에 대한 다양한 해결책을 제공

### ✅ 주요 API
- Executor 인터페이스
    - 스레드 풀을 관리하기 위한 인터페이스
    - 스레드 풀에서 작업을 실행할 수 있도록 하는 메서드들을 정의
- ExecutorService 인터페이스
    - Executor 인터페이스를 **확장**하여 작업의 생명주기를 관리하는 메서드들을 추가로 제공
        - 예를 들어, 작업 제출, 작업 완료를 기다림, 스레드 풀 종료 등을 관리
- ThreadPoolExecutor 클래스
    - ExecutorService 인터페이스를 구현한 클래스 중 하나로, 스레드 풀을 생성하고 관리하는 데 사용됨
    - 작업을 스레드에 할당하고, 스레드 풀의 크기 및 동작 방식을 구성
- Future 인터페이스
    - 비동기적인 작업의 결과를 나타내는 인터페이스
    - 작업의 현재 상태를 확인하거나 작업이 완료될 때 결과를 얻을 수 있음
- CompletableFuture 클래스
    - Future 인터페이스를 구현한 클래스 중 하나로, 비동기적인 작업을 효율적으로 처리할 수 있도록 도와줌
    - 작업의 연쇄적인 실행, 예외 처리, 타임아웃 설정 등을 지원
- ConcurrentMap 인터페이스 및 ConcurrentHashMap 클래스
    - 동시성을 지원하는 맵 구현체로, 여러 스레드에서 안전하게 접근 가능
    - 동기화된 메서드와 비동기적인 연산을 제공하여 효율적으로 동작
- BlockingQueue 인터페이스
    - 스레드 간의 안전한 데이터 교환을 위한 인터페이스
    - 다양한 블로킹 큐 구현체들이 있으며, 예를 들어 LinkedBlockingQueue, ArrayBlockingQueue, PriorityBlockingQueue 등이 있다.
- Semaphore 클래스
    - 특정 리소스에 대한 접근을 제한하는 데 사용되며, 동시에 리소스에 접근할 수 있는 허용된 스레드의 수 제어 가능
- CountDownLatch 클래스
    - 특정 이벤트가 발생하기 전에 스레드가 대기하도록 하는 동기화 도구
    - 지정된 횟수의 작업이 완료될 때까지 대기
- CyclicBarrier 클래스
    - 여러 스레드가 동시에 작업을 수행한 다음 모두가 완료될 때까지 기다리도록 하는 동기화 도구
    - 모든 스레드가 바리어를 통과할 때까지 대기하고, 그 후에는 다시 재사용됨

### ✅ 사용 예시
- ExecutorService 인터페이스
  ```java
  public class ConcurrentThreadExample {
      public static void main(String[] args) {
          // ExecutorService을 생성하여 스레드풀 생성
          ExecutorService executorService = Executors.newFixedThreadPool(5);

          // 작업 제출
          for (int i = 0; i < 10; i++) {
              executorService.submit(new MyTask(i));
          }

          // 작업 완료 후 스레드풀 종료
          executorService.shutdown();
      }

      static class MyTask implements Runnable {
          private final int taskId;

          public MyTask(int taskId) {
              this.taskId = taskId;
          }

          @Override
          public void run() {
              System.out.println("Task " + taskId + " is running on thread: " + Thread.currentThread().getName());
              // 작업 수행
          }
      }
  }
  ```

- ConcurrentHashMap 클래스
  ```java
  public class ConcurrentMapExample {
      public static void main(String[] args) {
          Map<Integer, String> concurrentMap = new ConcurrentHashMap<>();

          // 여러 스레드에서 동시에 맵에 접근하여 값을 추가
          Thread thread1 = new Thread(() -> {
              for (int i = 0; i < 1000; i++) {
                  concurrentMap.put(i, "Value" + i);
              }
          });

          Thread thread2 = new Thread(() -> {
              for (int i = 1000; i < 2000; i++) {
                  concurrentMap.put(i, "Value" + i);
              }
          });

          thread1.start();
          thread2.start();

          // 결과 출력
          System.out.println("Map size: " + concurrentMap.size());
      }
  }
  ```
### ✅ 자바 스레드(Thread)와의 주요 차이점
자바 스레드는 낮은 수준의 스레드 관리를 위한 API를 제공하는 반면, Concurrent 패키지는 더 높은 수준의 추상화를 통해 스레드 관리와 동기화를 간편하게 처리할 수 있도록 도와준다.
Concurrent 패키지는 병렬 처리와 동시성을 지원하는 데 더 특화되어 있다.
- 스레드(Thread)로 구현한 간단한 작업 큐를 Concurrent 패키지를 사용하여 변경하는 예시
    - 스레드(Thread)

      ```java
      public class SimpleTaskQueue {
          private Queue<Runnable> queue;
  
          public SimpleTaskQueue() {
              this.queue = new LinkedList<>();
          }
  
          public synchronized void addTask(Runnable task) {
              queue.add(task);
              notify(); // 대기중인 스레드에게 작업이 추가되었음을 알림
          }
  
          public synchronized Runnable getTask() throws InterruptedException {
              while (queue.isEmpty()) {
                  wait(); // 큐가 비어있으면 대기
              }
              return queue.poll();
          }
      }
      ```
    - Concurrent 패키지

      ```java
      public class ConcurrentTaskQueue {
          private BlockingQueue<Runnable> queue;
  
          public ConcurrentTaskQueue() {
              this.queue = new LinkedBlockingQueue<>();
         }
  
          public void addTask(Runnable task) {
              queue.offer(task); // BlockingQueue에서 제공하는 메서드로 바로 작업을 추가
          }
  
          public Runnable getTask() throws InterruptedException {
              return queue.take(); // BlockingQueue에서 제공하는 메서드로 작업을 가져옴
          }
      }
      ```
      

      
