## Process Vs Threads
**Process** is a program or an application. Eg, if we run a Java program or any Linux application, it is a process. Process occupies a memory space and every process has a unique process id or PID.

By definition **Thread** is a light weight process. A process can spawn one or multiple threads, i.e. one/multiple threads reside in a process. They occupy the same memory space occupied by a process. A process can create multiple threads for performing different and independent task like reading from database, processing data etc. 

Both process and thread are **independent path of execution** but there are significant differences between the two.

1. Different process occupies different memory space but different threads occupies the same memory space as occupied by its parent.
2. Context switching is much more efficient in threads than processes.
3. Inter thread communication is much more easier than inter process communication.

## Multithreading
When a process spawns multiple threads that does different task simultaneously then its called multi threading. A single core computer can execute only one thread at a time. But during multi threading, the core executes one thread (say it reads data from a file) and if this thread takes long, then the core will switch the another thread and starts executing that thread. Whereas when the first thread finishes the task, it will send an interrupt signal to the core. Since, the threads resides in the same memory space (memory space of its process) so its easy for the processor to shift from one thread to another. But if this same functionality has to be performed in multi processing then it will difficult for the processor to switch context from one process to another as these processes resides in different memory space and communication can be difficult between them. So multi-threading is much more efficient that multi-processing.

There are two types of thread in Java and they are **user thread** and **daemon thread**. When we run an application, **main** is the first user thread created. We can create user as well as daemon threads. When all the user threads are executed, JVM terminates the program.

User threads are the threads that we create in our application to perform some task where as daemon threads are those threads that we create in order to do some background task like Garbage Collecting etc. When all the user threads are executed, then JVM stops the application but in case of daemon threads, it is different. If all the daemon threads are executed then JVM does not shut down the application if the user threads are still alive. Also if the application is shut down, daemon thread might be still running in the background.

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

  }
}

Output:
Started t1
Started t2
Started t3
Ended t1
Ended t2
Ended t3
```
The processor first executes a run method of First thread t1, and prints `Started t1`. Now when the processor tries to execute the second statement, it finds out that the execution will take time, so it switches to another thread and prints `Started t2` and then `Started t3`. Now when the first thread is unblocked after 1sec, it will send an interrupt signal to the processor and the processor executes the remaining line `Ended t1`. So we see that processor is not blocked by any methods and it quickly switches from one thread to another whenever one thread takes long time. So this is how multithreading is implemented.

In the same exercise, if we remove the sleep method then processor is not blocked in any thread so it will completely execute the run method of one thread and move to the another thread. The output will be as follows:
```
Started t1
Ended t1
Started t2
Ended t2
Started t3
Ended t3
```
2. **Extending a Thread Class**
```
package advance.thread;

/**
 * Created by avishek on 9/30/17.
 */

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

  }
}

Output:
Started t1
Started t3
Started t2
Ended t1
Ended t3
Ended t2
```
## Runnable Vs Thread
There are two reasons why to create a thread by implementing Runnable interface rather than extending a Thread class.
1. The common reason is Java does not support multiple inheritance. So if a class extends Thread class then it cannot extend any other class. But if a class implements Runnable interface then it can extend any one class and also it can implement 'n' number of other interfaces too.

2. The other reason is we save a space. When we use a Runnable interface, we can create one object and attach different threads to it. But if we use Thread class, then we need to create different object for every thread as shown below:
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
