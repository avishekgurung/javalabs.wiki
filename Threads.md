## Process Vs Threads
**Process** is a program or an application. Eg, if we run a Java program or any Linux application, it is a process. Process occupies a memory space and every process has a unique process id or PID.

By definition **Thread** is a light weight process. A process can spawn one or multiple threads, i.e. one/multiple threads reside in a process. They occupy the same memory space occupied by a process. A process can create multiple threads for performing different and independent task like reading from database, processing data etc. 

Both process and thread are **independent path of execution** but there are significant differences between the two.

1. Different process occupies different memory space but different threads occupies the same memory space as occupied by its parent.
2. Context switching is much more efficient in threads than processes.
3. Inter thread communication is much more easier than inter process communication.

**NOTE**: A process will have atleast one thread. In Java program, there is a main thread which executes a main method.

## Multithreading
When a process spawns multiple threads to perform different task concurrently then its called multi threading. **A single core of a computer can execute only one thread at a time. (Always)** During multi threading, the core executes one thread (say it reads data from a file) and if this thread takes long, then the core will switch to another thread (say sending a message in a network) and starts executing that thread. Whereas when the first thread finishes the task, it will send a signal to the core (Thread Scheduler). When the core finishes the current task of sending a message through a network, then it will switch to the thread that finished reading of data. So we see here, that the core has not become idle at any point of time. If this same application has to be run in single threaded system, then the core will first complete the execution of first task and until and unless, the first task is not over, the core will wait and only then, it will move to the second task. So this is the efficiency of multithreading as we are efficiently using a processor/core.

Since, the threads resides in the same memory space (of its process) so its easy for the processor to shift from one thread to another. But if this same functionality has to be performed in multi processing then it will difficult for the processor to switch context from one process to another as these processes resides in different memory space and communication can be difficult between them. So multi-threading is much more efficient that multi-processing.

There are two types of thread in Java and they are **user thread** and **daemon thread**. When we run an application, **main** is the first user thread created. We can create user as well as daemon threads. When all the user threads are executed, JVM terminates the program.

User threads are the threads that we create in our application to perform some task where as daemon threads are those threads that we create in order to do some background task like Garbage Collecting etc. When all the user threads are executed, then JVM stops the application and shuts down the Daeson thread. If all the daemon threads are executed then JVM does not shut down the application if the user threads are still alive. Daemon threads are low priority thread and JVM shuts them down when all users threads are executed even if they are still running.

**NOTE**:Whenever we set priority to a thread, it does not mean that high priority threads will always be executed before low priority thread because thread execution is controlled by Thread Scheduler which is a part of Operating System implementation and JVM does not have much control over it.

## Implementation
There are two ways to implement a thread. 
1. Implementing a Runnable Interface
2. Extending a Thread class

Lets implement both of them one at a time.

1. **Implementing a Runnable Interface**
```
package advance.thread;

class DBOps implements Runnable {

  public void run() {
    System.out.println("Started " + Thread.currentThread().getName());
    try {
      Thread.sleep(1000);
    }
    catch (InterruptedException e) {
      e.printStackTrace();
    }
    System.out.println("Ended " + Thread.currentThread().getName());
  }
}

public class Test {

  public static void main(String[] args) {
    Thread t1 = new Thread(new DBOps(), "t1");
    t1.start();

    Thread t2 = new Thread(new DBOps(), "t2");
    t2.start();
    
    Thread t3 = new Thread(new DBOps(), "t3");
    t3.start();
    System.out.println("Finished main thread");
  }
}

Output:
Started t1
Started t2
Finished main thread
Started t3
Ended t1
Ended t2
Ended t3
```
The processor first executes a run method of First thread t1, and prints `Started t1`. Now when the processor tries to execute the second statement, it finds out that the execution will take time, so it switches to another thread and prints `Started t2` and then `Started t3`. Now when the first thread is unblocked after 1sec, it will send a signal to the processor and the processor executes the remaining line `Ended t1`. So we see that processor is not blocked by any methods and it quickly switches from one thread to another whenever one thread takes long time. So this is how multithreading is implemented.

In the same exercise, if we remove the sleep method then processor is not blocked in any thread so it will completely execute the run method of one thread and move to the another thread. The output will be as follows:
```
Started t1
Ended t1
Started t2
Ended t2
Finished main thread
Started t3
Ended t3
```
**NOTE**: Threads are not executed in the order we want, it depends on the OS.

2. **Extending a Thread Class**
```
package advance.thread;

class DBOps extends Thread{

  DBOps(String name) {
    super(name);
  }

  @Override
  public void run() {
    System.out.println("Started " + Thread.currentThread().getName());
    try {
      Thread.sleep(1000);
    }
    catch (InterruptedException e) {
      e.printStackTrace();
    }
    System.out.println("Ended " + Thread.currentThread().getName());
  }
}

public class Test {

  public static void main(String[] args) {
    Thread t1 = new DBOps("t1");
    t1.start();

    Thread t2 = new DBOps("t2");
    t2.start();

    Thread t3 = new DBOps("t3");
    t3.start();
    System.out.println("Finished main thread");
  }
}

Output:
Started t1
Finished main thread
Started t3
Started t2
Ended t1
Ended t3
Ended t2
```
## Runnable Vs Thread
There are two reasons why to create a thread by implementing Runnable interface rather than extending a Thread class.
1. The common reason is Java does not support multiple inheritance. So if a class extends Thread class then it cannot extend any other class. But if a class implements Runnable interface then it can extend any one class and also it can implement 'n' number of other interfaces too.

2. The other reason is we can save a space. When we use a Runnable interface, we can create one object and attach different threads to it. We also do not have to separately create new object as we can implement runnable interface by using Anonymous class which makes the implementation much easier in practical. But if we use Thread class, then we need to create different object for every thread as shown below:
```
package advance.thread;

class ImplementsRunnable implements Runnable {

  public void run() {
    System.out.println("Running " + Thread.currentThread().getName());
  }
}

class ExtendThreads extends Thread {

  ExtendThreads(String name) {
    super(name);
  }

  @Override
  public void run() {
    System.out.println("Running "+ Thread.currentThread().getName());
  }
}

public class Test {

  public static void main(String[] args) {
    ImplementsRunnable obj = new ImplementsRunnable();
    Thread t1 = new Thread(obj, "t1");
    Thread t2 = new Thread(obj, "t2");
    Thread t3 = new Thread(obj, "t3");
    t1.start();
    t2.start();
    t3.start();

    Thread r1 = new ExtendThreads("r1");
    Thread r2 = new ExtendThreads("r2");
    Thread r3 = new ExtendThreads("r3");
    r1.start();
    r2.start();
    r3.start();
  }
}

Output:
Running t1
Running t2
Running t3
Running r1
Running r2
Running r3
```
## How Thread.sleep() works?
Thread.sleep() calls Thread Schedular which pauses the execution of the thread and puts the thread in a 'wait' state for a specified time. When the time is over, the thread is set to 'runnable' state and waits for a CPU for further execution. Say a thread is put to 1s sleep. When 1s is over but the CPU is not free and it gets free only after 1s then this thread will be sleep for 2s. :+1: 

## join()
Sometimes we want one thread to start only when the other one has finished or we want a thread to start only if the first thread has finished or first thread has lived for n seconds. In such case, we use join() as follows:
```
package advance.thread;

class MyThread implements Runnable {

  public void run() {
    System.out.println("Started " + Thread.currentThread().getName());
    try {
      Thread.sleep(4000);
    }
    catch (InterruptedException e) {
      e.printStackTrace();
    }
    System.out.println("Ended " + Thread.currentThread().getName());
  }
}

public class Test {

  public static void main(String[] args) throws InterruptedException{
    MyThread obj = new MyThread();
    Thread t1 = new Thread(obj, "t1");
    Thread t2 = new Thread(obj, "t2");
    Thread t3 = new Thread(obj, "t3");

    t1.start();
    t1.join(2000); //Any other threads will run ONLY when t1 has lived for 2s or if t1 is dead before 2s
    t2.start();

    t1.join(); //Any other threads will run ONLY when t1 has completed
    t3.start();

    t1.join(); //Any other threads will run ONLY when t1 has completed
    t2.join(); //Any other threads will run ONLY when t2 has completed
    t3.join(); //Any other threads will run ONLY when t3 has completed

    System.out.println("Finished main thread");
  }
}

Output:
Started t1
Started t2
Ended t1
Started t3
Ended t2
Ended t3
Finished main thread
```
## Thread Life Cycle
1. **New**: When a thread is created by using new operator, the state of a thread is 'new'. It is still not alive and not controlled by Thread Scheduler.

2. **Runnable**: When we a start() method, the thread is in 'Runnable' state, meaning the Thread Schedular now puts in the thread pool and is ready to be run.

3. **Running**: When a processor (CPU) picks up the thread and starts running then it is in a 'Running' state.

4. **Wait/Blocked**: If a thread is blocked due to any reason (like using join, etc), then the thread is in 'Wait' state.

5. **Dead**: When the thread has finished executing, it will be in a 'Dead' state.

When we create a thread it will be in a 'new' state. When we start the thread, it will be in a 'Runnable' state. The Thread Schedular will now put this thread in a thread pool. This means that this thread is ready to be run by a processor. Say a processor is executing another thread then the above thread will continue to be in a 'Runnable' state. When the processor is free then this thread will be executed. The thread will now be in a 'Running' state. While executing, if the thread executes some blocking operations like reading big file etc, then the Thread Scheduler will put this thread in 'Block' state. After 10s, say this thread has finished reading the file, it will send a signal to Thread Scheduler which will now put this thread in a thread pool with 'Runnable' state. When processor is free, it picks up this thread and starts executing. When all the code of this thread is executed, the thread will finally go into 'Dead' state.

## wait(), notify() and notifyAll()
These are final methods are used for inter thread communication.

The wait() method halts the execution of a thread and keeps the thread in 'wait' state. Now for this thread to start executing, it has to be notified which is done by notify() method from another thread. The thread can wait for infinite amount of time or wait for N seconds depending on how we call the wait method (without or with parameter). 

Lets say, we have two threads in wait state and there is one thread that triggers the notify(), then any one thread can resume the execution. But which thread should resume the execution is decided by OS and not us. Like wise, notifyAll() will resume the execution of all threads but the order in which these threads are unblocked again depends on OS.

Lets write a simple example where we have a Waiter class which will have some threads that will wait and a Notifier class which will notify block thread.

```
package advance.thread;

class Message {
  private String message;

  Message(String message) {
    this.message = message;
  }

  public String getMessage() {
    return message;
  }

  public void setMessage(String message) {
    this.message = message;
  }
}

class Waiter implements Runnable {
  Message message;

  Waiter(Message message) {
    this.message = message;
  }

  public void run() {
    try {
      System.out.println(Thread.currentThread().getName() + " started and waiting");
      synchronized (message) {
        message.wait();
        System.out.println(Thread.currentThread().getName() + " notified and running");
        System.out.println("Message received: " + message.getMessage());
      }
    }
    catch (InterruptedException e) {
      e.printStackTrace();
    }
  }
}

class Notifier implements Runnable {
  private Message message;

  Notifier(Message message) {
    this.message = message;
  }

  public void run() {
    try {
      System.out.println(Thread.currentThread().getName() + " started");
      Thread.sleep(2000);
      synchronized (message) {
        System.out.println(Thread.currentThread().getName() + " sending notification");
        message.setMessage(message.getMessage() + " from Notifier");
        message.notify();
      }
    }
    catch (InterruptedException e) {
      e.printStackTrace();
    }
  }
}

public class Main {

  public static void main(String[] args) {
    Message message = new Message("Hello");
    Waiter waiter = new Waiter(message);

    Thread w1 = new Thread(waiter, "waiter 1");
    Thread w2 = new Thread(waiter, "waiter 2");
    w1.start();
    w2.start();

    Notifier notifier = new Notifier(message);
    Thread n1 = new Thread(notifier, "notifier 1");
    n1.start();
  }
}


OUTPUT:
waiter 1 started and waiting
waiter 2 started and waiting
notifier 1 started
notifier 1 sending notification
waiter 1 notified and running
Message received: Hello from Notifier
```
Explanation:
We created a message with a content 'Hellow'. We created two Waiter threads that will wait on the Message object. We started the Notifier thread with the message object. The notifier thread waits for 2s and then, modifies the message and sends the notification. One of the waiting thread receives the notification and then starts the remaining execution. There are following points to note from this example:
1. Any one of the two threads can be notified. We cannot chose which thread should be notified. It depends on OS.
2. The message content is changed by the Notifier and the new changed content is received by the Waiter.
3. The application does not stop. This is because, one of the thread is still waiting so we have to manually stop this application. If we use notifyAll() then both the Waiter will be notified and programs stops.

## Thread Safety
It is very import to maintain data consistency when we are using Threads. Updating any field is not an atomic process(one step process which cannot be further divided) but it involves reading a field, doing some processing and finally assigning the processed value to the field. So in multi-threading, there is high chance that such operations might go berserk and give unexpected results.

Example:
```
public class Main {
  int count = 0;

  public void process() {
    try {
      Thread.sleep(500);
    }
    catch (InterruptedException e) {
      e.printStackTrace();
    }
  }

  public static void main(String[] args) throws InterruptedException {
    final Main main = new Main();
    final Object mock = new Object();

    Thread t1 = new Thread(new Runnable() {
      public void run() {
        for(int i=0;i < 4; i++) {
          main.process();
          main.count++;
        }
      }
    });

    Thread t2 = new Thread(new Runnable() {
      public void run() {
        for(int i=0;i < 4; i++) {
          main.process();
          main.count++;
        }
      }
    });

    t1.start();
    t2.start();

    t1.join();
    t2.join();
    System.out.println(main.count);
  }
}
```
In this example, we expect the result to be 8 but the result is pretty in-consistent and might be 6 or 7 or 8. This is because the same resource (variable count) are being used by two threads concurrently. So one thread might have read the value from count but by the time it processes and assigns the value to the variable, the other thread might have already read it. Hence as result, we have get a result less than 8.

There are different ways to fix data-inconsistency in a multi-threaded environment.
1. Using Synchronization (this is the most used and efficient way to make resource thread-safe)
2. Using thread safe classes like StringBuffer, ConcurrentHashMap etc.
3. Using Atomic Wrapper classes, locks, volatile keywords etc.

**Synchronization** is the best way to make a resource thread-safe. Java implements synchronization by using **synchronized** keyword. We can apply synchronization on a method or on a block of code. These are the following features of synchronization:
1. It locks a given resource and makes it available only to one thread whereas the other thread that relies on this resource will be in a waiting state.
2. Applying synchronization on a method locks the object. Applying synchronization on a static class locks the class. So its always a best practice to using synchronization on a block of code.
3. `synchronize(this)` will lock the object.
4. As a best practice, we create private dummy object and use synchronization on that object.
5. Synchronization provides data integrity but at the cost of performance.
6. Synchronization cannot be applied on constructor and variables.
7. Synchronization should not be applied on Objects that exists in a constant pool. Eg, we should not apply synchronization in a String because if we do so then we will lock that string. So if another unrelated code, creates a new string with the same content (since string is not created) then this string will be locked for both the references.

The above data inconsistency can be handled as follows:
```
package practice;

public class Main {
  int count = 0;

  public void process() {
    try {
      Thread.sleep(500);
    }
    catch (InterruptedException e) {
      e.printStackTrace();
    }
  }

  public static void main(String[] args) throws InterruptedException {
    final Main main = new Main();
    final Object mock = new Object();

    Thread t1 = new Thread(new Runnable() {
      public void run() {
        for(int i=0;i < 4; i++) {
          main.process();
          synchronized (mock) {
            main.count++;
          }
        }
      }
    });

    Thread t2 = new Thread(new Runnable() {
      public void run() {
        for(int i=0;i < 4; i++) {
          main.process();
          synchronized (mock) {
            main.count++;
          }
        }
      }
    });

    t1.start();
    t2.start();

    t1.join();
    t2.join();
    System.out.println(main.count);
  }
}
```
This code will always give a result as 8.

## Daemon Thread
We already learned that Daemon thread are low priority threads and JVM does not care if the daemon thread is running or not because when all user threads are completed, JVM shuts down the application and daemon thread.
We create daemon thread by using a method setDaemon(true) and check if a thread is daemon or not by using isDaemon().

```
  public static void main(String[] args) throws Exception {

    Message message = new Message();

    Thread t1 = new Thread(new Runnable() {
      @Override
      public void run() {

        try {
          for(int i=0; i < 10; i++) {
            System.out.println(i);
            Thread.sleep(1000);
            System.out.println(i);
          }
        }
        catch (InterruptedException e) {}
      }
    });

    t1.setDaemon(true);
    System.out.println(t1.isDaemon());
    t1.start();
    System.out.println("Main thread over");
  }
```
The output is:
```
true
Main thread over
0
```
Explanation:
We set a thread as daemon so the first output is "true". The main method text will be executed. The run method might be executed once for the first statement but other remaining for loop statements will not be executed as the JVM will not wait for daemon thread once application thread is dead.

## Thread Local
We use 'synchronized' when we want to make a data consistent when multiple threads are using it. But if we want to keep a separate copy of variable for every thread, then this functionality can be achieved by Thread Local. A variable declared as ThreadLocal belongs only to a Thread and does not belong to an object or a class.
```
class ThreadVar {
  //Thread local without any initialisation.
  ThreadLocal<Integer> counter1 = new ThreadLocal<>();

  //Thread local with initialised value.
  ThreadLocal<Integer> counter2 = new ThreadLocal() {
    protected Integer initialValue() {
      return 10;
    }
  };
}

public class Practice {
  public static void main(String[] args) throws Exception {

    ThreadVar threadVar = new ThreadVar();

    Thread t1 = new Thread(new Runnable() {
      @Override
      public void run() {
        try {
          threadVar.counter1.set(0);
          for(int i=0; i < 5; i++) {
            Thread.sleep(100);
            int counter1 = threadVar.counter1.get() + 1;
            threadVar.counter1.set(counter1);

            int counter2 = threadVar.counter2.get() + 1;
            threadVar.counter2.set(counter2);

          }
          System.out.println(threadVar.counter1.get());
          System.out.println(threadVar.counter2.get());
          threadVar.counter1.remove();
          threadVar.counter2.remove();
        }
        catch (InterruptedException e) {}
      }
    });

    Thread t2 = new Thread(new Runnable() {
      @Override
      public void run() {
        try {
          threadVar.counter1.set(0);
          for(int i=0; i < 5; i++) {
            Thread.sleep(100);
            int counter1 = threadVar.counter1.get() + 1;
            threadVar.counter1.set(counter1);

            int counter2 = threadVar.counter2.get() + 1;
            threadVar.counter2.set(counter2);

          }
          System.out.println(threadVar.counter1.get());
          System.out.println(threadVar.counter2.get());
          threadVar.counter1.remove();
          threadVar.counter2.remove();
        }
        catch (InterruptedException e) {}
      }
    });

    t1.start();
    t2.start();
  }
```
We use get() and set() to fetch and assign value to thread local variables. We can also initialise the thread local variable with a fixed value.

Thread local variables should be used with care and there are few things that needs to be understood:
* Thread Local variable belongs only to Thread and not an object or class. So once the thread dies, the thread local variable of that thread also does along with it.
* In most of the Java applications, a thread pool is maintained for better performance. When we finish using a thread, the thread does not die but is sent to the thread pool. So if we forget to free the thread local variable then this will cause a memory as GC would never collect it.

## Thread dump
If an application hangs or freezes in production then it could be because it has consumed all the RAM. So in order to identify such bugs, thread dump is a good way to debug. There are many applications that stores the dump of a thread which contains thread information like thread name, priority, status etc. Eg of one such tool is jstack. We can give pid to "jstack PID >> my_thread_dump.txt", it will create a dump for us.

## Deadlock
DeadLock is a situation where two or more threads are blocked forever. It usually happens when thread1 has locked the resource when thread2 wants to use and thread2 has locked a resource which thread1 wants to use.
```
public class Practice {
  private static Object resource1 = new Object();
  private static Object resource2 = new Object();

  public static void main(String[] args) throws Exception {

    Thread t1 = new Thread(new Runnable() {
      @Override
      public void run() {
       try {
         synchronized (resource1) {
           System.out.println("Thread 1 holding resource 1");
           Thread.sleep(1000);
           System.out.println("Thread 1 waiting for resource 2");
           synchronized (resource2) {
             System.out.println("Thread 1 holding resource 2");
           }
         }
       }
       catch (InterruptedException e) {}
      }
    });

    Thread t2 = new Thread(new Runnable() {
      @Override
      public void run() {
        try {
          synchronized (resource2) {
            System.out.println("Thread 2 holding resource 2");
            Thread.sleep(1000);
            System.out.println("Thread 2 waiting for resource 1");
            synchronized (resource1) {
              System.out.println("Thread 2 holding resource 1");
            }
          }
        }
        catch (InterruptedException e) {}
      }
    });

    t1.start();
    t2.start();
  }
}
```
Here the similar situation happens. Lets understand the lock here:
1. Resource 1 is locked by Thread 1. The sleep(1000) takes thread 1 to wait state.
2. Resource 2 is locked by Thread 2. The sleep(1000) takes thread 2 to wait state.
3. When 1000s is over, thread 1 tries to use resource 2. But resource 2 is still used by Thread 2. And resource 2 will be free only when Thread 2 has an access to resource 1. But resource 1 will be freed only thread 1 has access to resource 2.

Deadlock can be detected by Thread Dump. Deadlock can be avoided by
* Using nested syncronization
* We see that deadlock arrives when one thread keeps waiting for other. So rather than waiting indefinitely, we can use join(). The above deadlock can be easily fixed by using join as follows:
```
    t1.start();
    t1.join();
    t2.start();
```

## Thread Pool
A thread pool is a pool containing fixed number of threads. We can pick a thread from the pool, use it and then send it again back to the pool. If the pool has 5 threads then the application can support 5 concurrent task. Thread pool allows us to use resource in a controlled manner. Creating unlimited threads might exhaust our system or might affect the other process in the system. So rather than recklessly creating threads, we can create a thread pool with limited threads and use them. The ExecutorService of Java allows us to create thread pool as follows. It also allows us to combine results of all the threads as follows:

```
class Worker implements Runnable{
  Random random = new Random();
  String name;
  Worker(String name) {
    this.name = name;
  }

  @Override
  public void run() {
    System.out.println("Worker: " + name + " started by " + Thread.currentThread().getName());
    int result = work();
    Practice.results.add(result);
    System.out.println("Worker: " + name + " completed by " + Thread.currentThread().getName());
  }

  private int work() {
    int randomNumber = getRandom();
    try {
      Thread.sleep(randomNumber * 1000);
    }
    catch (InterruptedException e) {}
    return randomNumber;
  }

  private int getRandom() {
    int randomNumber = 0;
    randomNumber = random.nextInt(5) + 1;
    return randomNumber;
  }

}

public class Practice {
  public static List<Integer> results = new ArrayList<>();

  public static void main(String[] args) {
    final int THREAD_COUNT = 5;

    ExecutorService executorService = Executors.newFixedThreadPool(THREAD_COUNT);

    for(int i=1; i < 20; i++) {
      Worker worker = new Worker(i+"");
      executorService.execute(worker);
    }
    executorService.shutdown();
    while(!executorService.isTerminated()) {}

    //compute the result of all the threads
    int sum = 0;
    for(Integer result : results) {
      System.out.println("Result: " + result);
      sum+=result;
    }
    System.out.println("Total result: " + sum);
  }
}
```
We create a thread pool with 5 threads. The program starts with each thread picking up the task. The moment one
thread finishes a task, it picks up another task. This is an efficient way to use a resource. Check the output properly.

## Atomic Vs Volatile
Volatile has a concept of visibility. A value changed by one thread will be made visible to another thread. Eg, lets say that one thread is running an infinite loop which will terminate when a flag is false. Now, we can use another thread to make this flag false. Eg, boolean flag = true;

But volatile cannot be used for cases like: int count = 0; And two threads are incrementing the count. This is because count++ is not an atomic operation. The value is read, computed and then stored. So two threads might read the value at the same time which might result in same computed value to be assigned.

So to fix such cases, we use atomic variables as follows:
```	    
AtomicInteger count = new AtomicInteger(0);
count.incrementAndGet();
System.out.println(count);
```
Atomic variables uses an algorithm Compare And Swap (CAS). Lets say that we want to increment a variable count. Let O be the old value stored in a memory M. The value O is read and then computed(incremented in this case). Let N be the new computed value. Now before assigning new value N to a memory M, we first check if the old value in M is still O or not.

* If the old value is still O in M: This means that other thread have not replaced the value in M. So we store our new computed value N in M.

* If the old value in M is not O: This means that other thread have already read and computed and stored the new value in M. So we do not add our new value N in M. But we again follow the above same procedure from beginning. i.e. we will again read a value from M, increment it and check if old value has again changed or not. We repeat this process until our new value N is added in M.

In both the above cases, we return the value from M.
So for visibility we use volatile(rare usage) but for data consistency we use atomic.

## Callable and Future
We know that Runnable is an interface that has the 'run' method. Likewise, Callable is an interface that has the 'call' method. There are several differences between the two:

* **Callable cannot create thread**: Runnable object creates a thread but Callable does not create a thread. This means a Runnable object has 'start()' method that spawns a thread and runs a thread but Callable does not have such method and needs to be fed to ExecutorService where a thread from ExecutorService executes the 'call' method of Callable.

* **Return**: While Runnable runs independently from main method and cannot return anything. The significant feature of Callable is that it can return an Object. This is the main reason why Callable was introduced as it can return value which can be useful. The Generic in Callable indicates the return type of 'call' method. Any value that Callable returns has to be stored and it can be stored only in Future. Future is like promise for JS developers. So this is the only use of future.

* **Exception**: Callable is capable of throwing an Exception whereas Runnable cannot.

A simple example of Callable is as follows:

```
Callable<String> callableTask = () -> {
            Thread.sleep(1000);
            return "Done";
        };

        ExecutorService executorService = Executors.newSingleThreadExecutor();
        Future<String> future = executorService.submit(callableTask);
        System.out.println(future.get());
        executorService.shutdown();
        System.out.println("Main Thread completed");

     Output
     	Done
		Main Thread completed
```
We can define Callable without Lambda and can be directly overrite call() as follows:
```
Callable<String> callableTask = new Callable<String>() {
            @Override
            public String call() throws Exception {
                Thread.sleep(1000);
                return "Done";
            }
        };
```
This supports on old Java versions however Lambda supports only in recent versions.

* Future.get() 
Whenever we use Callable without Future, i.e. whenever we use Callable but do not want its return, then Callable work just as Runnable. The ExecutorService spawns a new thread, call run() and the main thread keeps executing without waiting for the run() to finish. But the working of the program changes completely when we use Future.get(). Using get() halts the program until a call() is not completed. If we use Future.get() at line # 20, then no statement after line# 20 will execute until call() is finished. So this would basically mean that all the lines that needs result from call() has to be written after future.get()

Lets understand with an example. Lets say we have a method called 'dependentMethod' that needs two arguments. These two arguments are returned by two different methods. And these two methods are independent of one another. So in this case, we can run one in Callable and one as usual.

```
public static void main(String[] args) throws Exception {
		        Callable<String> callableTask = () -> {
		            Thread.sleep(1000);
		            return "callable";
		        };
		        
		        ExecutorService executorService = Executors.newSingleThreadExecutor();
		        Future<String> future = executorService.submit(callableTask);
		        String resInd = independentMethod();
		        String resFut = future.get();
		        dependentMethod(resFut, resInd);

		        System.out.println("Main Thread completed");
		        executorService.shutdown();

		    }

		    private static String independentMethod () {
		        System.out.println("independentMethod completed");
		        return "independentMethod";
		    }

		    private static void dependentMethod (String arg1, String arg2) {
		        System.out.println("dependentMethod completed with " + arg1 + " " + arg2);
		    }
	

		 Output: 
		 	independentMethod completed
			dependentMethod completed with callable independentMethod
			Main Thread completed

			But the first line is printed much before.
```
**Realtime Example** Now that we know how Callable is used. Lets see when does it standout from Runnable. Lets consider a scenario where we have a queue of elements. And each element has to be processed. Processing of each element is heavy and take some time. But processing of each element is independent. So here, we can use Runnable and execute each elements parallely. But lets assume that after processing each element, we need to combine the result together. Runnable will fail now or will need a hack to solve it. This is when Callable comes into play.

```
		public class Main {

		    public static void main(String[] args) throws Exception {
		        Queue<Integer> queue = new LinkedList<>();
		        int n = 10;

		        for(int i=1; i <=n; i++) ((LinkedList<Integer>) queue).add(i);

		        //apiCallWithSingleThread(queue);
		        //apiCallWithMultiThread(queue);
		        apiCallWithMultiThreadAndResponseProcess(queue);

		    }

		    public static int heavyComputationProcess(int n) {
		        try {
		            Thread.sleep(1000);
		        } catch (Exception e) {}
		        System.out.println(new Date() + " computation completed for " + n);
		        return n;
		    }

		    private static void apiCallWithSingleThread(Queue<Integer> queue) {
		        long startTime = new Date().getTime();

		        while(!queue.isEmpty()) {
		            heavyComputationProcess(queue.remove());
		        }

		        long endTime = new Date().getTime();
		        System.out.println("Single Thread Execution Completion: " + (endTime - startTime)/1000 + " seconds");

		    }

		    private static void apiCallWithMultiThread(Queue<Integer> queue) {
		        long startTime = new Date().getTime();
		        ExecutorService executorService = Executors.newFixedThreadPool(5);

		        while(!queue.isEmpty()) {
		            Thread thread = new Thread(() -> {
		               heavyComputationProcess(queue.remove());
		            });
		            executorService.submit(thread);
		        }

		        executorService.shutdown();
		        while(!executorService.isTerminated()) {}

		        long endTime = new Date().getTime();
		        System.out.println("Multi Thread Execution Completion: " + (endTime - startTime)/1000 + " seconds");
		    }


		    public static void apiCallWithMultiThreadAndResponseProcess(Queue<Integer> queue) throws Exception {
		        long startTime = new Date().getTime();
		        ExecutorService executorService = Executors.newFixedThreadPool(5);
		        List<Future<Integer>> futures = new ArrayList<>();
		        
		        while(!queue.isEmpty()) {

		            Callable<Integer> callable = () -> {
		                if(!queue.isEmpty())
		                    return heavyComputationProcess(queue.remove());
		                else return 0;
		            };

		            Future<Integer> future = executorService.submit(callable);
		            futures.add(future);
		        }

		        int sum = 0;
		        for(Future<Integer> future : futures) {
		            sum = sum + future.get();
		        }
		        executorService.shutdown();
		        System.out.println("Sum: " + sum);
		        System.out.println("Multi Thread Execution Completion: " + (new Date().getTime() - startTime)/1000 + " seconds");
		    }
		}
```



## Exercises
Exercise 1: Basic Producer Consumer
The producer is a method that goes on producing number and the consumer just consumes the number.
```
class Message {
    int number;
}

class PubSub {

    private static int counter = 1;
    private static int SLEEP_TIME = 500;

    public static void main(String args[]) throws InterruptedException {

        Message message = new Message();

        Thread producer = new Thread(new Runnable() {
            public void run() {
                try {
                    while (true) {
                        Thread.sleep(SLEEP_TIME);
                        synchronized(message) {
                            message.number = counter;
                            System.out.println("Sending: " + counter++);
                            message.notify();
                        }
                    }
                } catch (InterruptedException e) {}
            }
        });


        Thread consumer = new Thread(new Runnable() {

            public void run() {

                try {

                    while (true) {
                        synchronized(message) {
                            message.wait();
                            System.out.println("Received: " + message.number + "\n");
                        }
                    }
                } catch (InterruptedException e) {}

            }

        });

        producer.start();
        consumer.start();

        producer.join();
        consumer.join();

    }

}
```


Exercise 2:
We have a queue which is full of integers. We need to two threads to consume data from this queue such that no
data should be consumed by two threads. Each data should be consumed by only one thread. The thread should run
until all the data is exhausted in the queue.
```
public class Practice {
  private static Object dummy = new Object();
  private static Queue<Integer> queue = new LinkedList<>();

  private static void fillQueue(int n) {
    for(int i=1; i <=n; i++) {
      queue.add(i);
    }
  }

  private static int getDataFromQueue() {
    synchronized (dummy) {
      if(!queue.isEmpty()) {
        return queue.remove();
      }
      return -1;
    }
  }

  public static void main(String[] args) throws InterruptedException{
    fillQueue(10);

    Thread t1 = new Thread(new Runnable() {
      public void run() {
        try {
          while(true) {
            int data = getDataFromQueue();
            if(data == -1) break;
            Thread.sleep(500);
            System.out.println(data + " consumed by " + Thread.currentThread().getName());
          }
        }
        catch (InterruptedException e) { }
      }
    });

    Thread t2 = new Thread(new Runnable() {
      @Override
      public void run() {
        try {
          while(true) {
            int data = getDataFromQueue();
            if(data == -1) break;
            Thread.sleep(500);
            System.out.println(data + " consumed by " + Thread.currentThread().getName());
          }
        }
        catch (InterruptedException e){}
      }
    });

    t1.start();
    t2.start();

    t1.join();
    t2.join();
  }
}
```

Example 3: Printing a natural number in an order by using two threads where first thread prints only odd whereas second thread prints only even.
```
package practice;
class Test {

  private static boolean oddFlag = true;
  int count = 1;

  private void oddPrinter() {
    synchronized (this) {
      while(true) {
        try {
          if(oddFlag) {
            Thread.sleep(1000);
            System.out.println(Thread.currentThread().getName() + ": " + count++);
            oddFlag = !oddFlag;
            notify();
          }
          else {
            wait();
          }
        }
        catch (InterruptedException e) {
          e.printStackTrace();
        }
      }
    }
  }

  private void evenPrinter() {
    synchronized (this) {
      while (true) {
        try {
          if(!oddFlag) {
            Thread.sleep(1000);
            System.out.println(Thread.currentThread().getName() + ": " + count++);
            oddFlag = !oddFlag;
            notify();
          }
          else {
            wait();
          }
        }
        catch (InterruptedException e) {
          e.printStackTrace();
        }
      }
    }
  }


  public static void main(String[] args) {
    final Test test = new Test();

    Thread t1 = new Thread(new Runnable() {
      public void run() {
        test.oddPrinter();
      }
    }, "Thread 1");

    Thread t2 = new Thread(new Runnable() {
      public void run() {
        test.evenPrinter();
      }
    }, "Thread 2");

    t1.start();
    t2.start();
  }
}
```
Alternative Efficient solution
```
public class Practice {
  private static Object dummy = new Object();
  private static int counter = 1;
  public static void main(String[] args) throws InterruptedException{
    
    Thread t1 = new Thread(new Runnable() {
      @Override
      public void run() {

        try {
          while(true) {
            Thread.sleep(500);
            synchronized (dummy) {
              System.out.println(counter++);
              dummy.notify();
              dummy.wait();
            }
          }
        }
        catch (InterruptedException e){}

      }
    });

    Thread t2 = new Thread(new Runnable() {
      @Override
      public void run() {
        try {
          while(true) {
            synchronized (dummy) {
              dummy.wait();
              System.out.println(counter++);
              dummy.notify();
            }
          }
        }
        catch (InterruptedException e){}
      }
    });

    t1.start();
    t2.start();

    t1.join();
    t2.join();
  }
}
```