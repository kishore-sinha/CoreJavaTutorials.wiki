Java MultiThread Tutorial Wiki

# Introduction
* Java multithreading concept is implemented by two models.

 1. Green Thread Model
 2. Native OS model

* **Thread :**  Flow of execution
#### Multitasking
Executing several task simultaneously is a concept of multitasking. There are two types of multitasking.

* **Process Based Multitasking  :**
Executing several task simultaneously where each task is separate independent program (process) is called process based multitasking. Example, while typing java program in editor, we can listen audio song from the same system and at the time we can download from file from internet. All these task will be executed simultaneously and independent of each other. Hence it is process based multitasking. It is best suitable at OS level.

* **Thread Based Multitasking  :**
Executing several task simultaneously where each task is separate independent part of same program is called Thread Based multitasking and each independent part is called a Thread. It is best suitable at programmatic level.

* Whether Process based or Thread based multitasking, the main purpose is to reduce response time of system and to improve performance.
* The main application of multithreading are following
   1. To develop multimedia graphic
   2. To develop animations
   3. To develop video games
   4. To develop web/Application servers etc

* When compared with old languages, developing multithreaded applications in Java is very easy. Java provides inbuilt support for multi threading with rich API(Thread, Runnable, ThreadGroup....).

# Ways to define Thread
* We can define a Thread in following two ways.

#### By extending Thread Class
```
class MyThread extends Thread
{
   public void run(){
      for(int i=0;i<10;i++){
         System.out.println("Child Thread");
      }
   }
}
** This is called defining a Thread. Code inside run() method is called Job.

class ThreadDemo
{
    public static void main(String arg[]){
        MyThread t = new MyThread(); //----> Thread Instantiation
        t.start(); //----> Starting of a Thread
        for(int j=0;j<10;j++){
           System.out.println("Main Thread");
        }
    }
}
** Main Thread is responsible of creating Child Thread and will run simultaneously.
```

**Thread Scheduler**
* It is part of JVM.
* It is responsible to schedule threads i.e; if multiple threads are waiting to get chance of execution then in which order threads will be executed is decided by Thread Scheduler.
* We can not expect algorithm followed by Thread Scheduler, it is varied from JVM to JVM. Hence we can not expect threads execution order & exact output. We can ONLY provide several outputs.

**Difference Between t.start() & t.run()**
* In the case of t.start(), a new thread will be created by Thread Class which is responsible for the execution of run() method.
* But in case of t.run(), new thread will not be created & run() method will be executed just like a normal method call by main thread.
* Hence in the above program, if we replace t.start() with t.run(), then output is Child Thread followed by Main Thread.
* This total output produced by only main thread.

**Importance of Thread Class start() method**
* It is responsible to register thread with Thread Scheduler & all other mandatory activities. Hence without executing Thread case start(), there is no chance of starting Thread in Java.
* Due to this, it is considered as heart of multithreading.

```
start()
{
1. Register this thread with Thread Scheduler.
2. Perform all other mandatory activities.
3. Invoke run() method.
}
```

**Overloading of run() method**
* Overloading of run() method is always possible. But Thread class start() method can invoke no-arg run() method. The other overloaded method we have to call explicitly like a normal method call.
```
class MyThread extends Thread
{
   public void run(){
        System.out.println("no-arg run");
   }
   public void run(int i){
        System.out.println("int-arg run");
   }
}

class ThreadDemo
{
    public static void main(String arg[]){
        MyThread t = new MyThread();
        t.start();
    }
}
Output : no-arg run
```

**Not Overriding run() method**
* If we are not overriding run() method then Thread Class run() method will be executed which has empty implementation.
* Hence we will not get any output.

```
class MyThread extends Thread
{
   
}

class ThreadDemo
{
    public static void main(String arg[]){
        MyThread t = new MyThread();
        t.start();
    }
}
Output : no output
```
* It is highly recommended to override run() method otherwise don't go for multithread concept.

**Overriding of start() method**
* If we override start() method, then our start() method will be executed just like a normal method call & new thread will not be created.
```
class MyThread extends Thread
{
   public void start(){
      System.out.println("start method");
   }
   public void run(){
      System.out.println("run method");
   }
}

class ThreadDemo
{
    public static void main(String arg[]){
        MyThread t = new MyThread();
        t.start();
        System.out.println("main method");
    }
}
Output : 
start method
main method
* this output is produced by only main thread.
```
* It is not recommended to override start() method, otherwise don't go for multithreading concept.

**Use of super.start() in Override of start() method**
```
class MyThread extends Thread
{
   public void start(){
      super.start();
      System.out.println("start method");
   }
   public void run(){
      System.out.println("run method");
   }
}

class ThreadDemo
{
    public static void main(String arg[]){
        MyThread t = new MyThread();
        t.start();
        System.out.println("main method");
    }
}
Output : 
start method
run method
main method
```
* In this case, new thread will be created by calling super.start() and then run() method will be called.

**LifeCycle of Thread**
```
New/Born State ------t.start()------->Ready/Runnable State ----Thread Scheduler allocate process-------->
Running State-----run() completed--------->Dead State
```

**IllegalThreadStateException**

* After starting a thread, if we are trying to re-start the same thread then we will get runtime exception saying IllegalThreadStateException.

```
class MyThread extends Thread
{
   public void run(){
      System.out.println("run method");
   }
}

class ThreadDemo
{
    public static void main(String arg[]){
        MyThread t = new MyThread();
        t.start();
        System.out.println("main method");
        t.start();
    }
}
Output : 
run method
main method
RunTimeException : IllegalThreadStateException
```

#### By implementing Runnable Interface

* We can define a Thread by implementing Runnable interface
```
MyThread ------->Thread-------->Runnable
My Runnable ------------------->Runnable
```
* Runnable Interface present in java.lang package, and it contains only one method, public void run().

```
class MyRunnable implements Runnable
{
   public void run(){
      for(int i=0;i<10;i++){
         System.out.println("Child Thread");
      }
   }
}
* This is called Defining a Thread

class ThreadDemo
{
    public static void main(String arg[]){
        MyRunnable r = new MyRunnable(); //--->Creating Runnable Object
        Thread t = new Thread(r);
        t.start();            |-------> Target Runnable
        for(int j=0;j<10;j++){
            System.out.println("Main Thread");
        }
    }
}
Output : Mixed output & can not tell exact output
```
**Various Cases**

```
MyRunnable r = new MyRunnable();
Thread t1 = new Thread();
Thread t2 = new Thread(r);
```
    1. t1.start() -- New thread will be created which is responsible for the execution of Thread class run() method, which has empty implementation.
    2. t1.run() -- NO new thread will be created & Thread class run() method will be executed just like normal method call.
    3. t2.start() -- New thread will be created which is responsible for the execution of MyRunnable class run() method.
    4. t2.run() -- NO New thread will be created & MyRunnable run() method will be executed just like normal method call.
    5. r.start() -- Get CE: can not find symbol : method start()
    6. r.run() -- MyRunnable class run() method will be called just like normal method call.

**Best way to define Thread :**   
* Implements Runnable approach is recommended. 
* In first approach, class always extends Thread class, there is no chance of extending any other class. Hence we are missing inheritance benefit.
* In the second approach, while implementing Runnable interface we can extend any other class. Hence we won't miss inheritance benefit.

**Thread Class Constructors**

     1. Thread t = new Thread();
     2. Thread t = new Thread(Runnable r);
     3. Thread t = new Thread(String name);
     4. Thread t = new Thread(Runnable r, String name);
     5. Thread t = new Thread(ThreadGroup g, Runnable r);
     6. Thread t = new Thread(ThreadGroup g, String name);
     7. Thread t = new Thread(ThreadGroup g, Runnable r, String name);
     8. Thread t = new Thread(ThreadGroup g, Runnable r, String name, long stackTrace);


# Getting & Setting Name of Thread
* Every Thread in Java has some name. It may be default name generated by JVM or customized name provided by programmer.
* We can get & set name of a Thread by using the following two methods of Thread class.

       1. public final string getName();
       2. public final void setName(String name);

```
class MyThread extends Thread
{
}

class ThreadDemo
{
    public static void main(String arg[]){
        System.out.println(Thread.currentThread().getName()); //Current Executing Thread Object
        MyThread t = new MyThread();
        System.out.println(t.getName()); //Get Thread Name
        Thread.currentThread().setName("My Thread Name"); //Set Thread Name
        System.out.println(Thread.currentThread().getName());
    }
}
Output : 
main
Thread-0
My Thread Name
```
* We can get current executing thread object by using `Thread.currentThread()`.

# Thread Priority
* Every thread in Java has some priority. It may be default priority generated by JVM or customized priority provided by programmer.
* Valid range of Thread priority is 1 to 10 where 1 is min priority & 10 is max priority.
* Thread class defines following constants to represent some standard priorities.

        1. Thread.MIN_PRIORITY = 1
        2. Thread.NORM_PRIORITY = 5
        3. Thread.MAX_PRIORITY = 10

* Thread scheduler will use priorities while allocating processor.
* Thread which is having highest priority will get the chance first.
* If two Threads having same priority then we can not expect exact execution order. It depends on Thread scheduler.
* Thread class defines following methods to get & set priority of a thread.

         1. public final int getPriority();
         2. public final void setPriority(int p); 

* Allowed priority value range 1 to 10 other wise RuntimeException:IllegalArgumentExection.

#### Default Priority ####
* The default priority only for the main thread is 5.
* But for all remaining threads default priority will be inherited from parent to child. ie; whatever priority parent thread has the same priority will be there for child thread.
* Thread will creates the child Thread is called parent thread. In below example. main thread is parent thread and MyThread is child thread.

```
class MyThread extends Thread
{
}

class ThreadDemo
{
    public static void main(String arg[]){
        System.out.println(Thread.currentThread().getPriority());
        //Thread.currentThread().getPriority(15); //RE:IllegalArgumentException
        Thread.currentThread().setPriority(7);
        MyThread t = new MyThread();
        System.out.println(Thread.currentThread().getPriority());
    }
}
Output : 
5
7

* If we comment code to set priority, then child thread priority will become 5.
```

* Another example of setPriority
```
class MyThread extends Thread
{
   public void run(){
      for(int i=0;i<10;i++){
         System.out.println("Child Thread");
      }
   }
}

class ThreadDemo
{
    public static void main(String arg[]){
        MyThread t = new MyThread();
        t.setPriority(10);
        t.start(); 
        for(int j=0;j<10;j++){
           System.out.println("Main Thread");
        }
    }
}

OutPut: Ideal output should be First child thread should be executed first because of high priority & then main thread should get executed. But it may not provide expected output due to platform dependencies.

* If we comment setPriority line then main & child will have same priority 5 and hence we can not execution 
order & exact output.
```
* Some platforms won't provide proper support for thread priorities.

# Methods to prevent Thread Execution
* We can prevent thread execution by using following methods.

        1. yield()
        2. join()
        3. sleep()

#### yield() method ####
* Purpose : It causes to pause current executing thread to give the chance for waiting threads of same priority.
* If there is no waiting thread or all waiting threads have low priority then same current thread can continue its execution.
* If multiple threads are waiting with same priority then which waiting thread will get chance we can not expect. It depends on Thread scheduler.
* The thread which is yielded, moved to waiting state, and when it will get the chance once again, it depends on Thread scheduler. We can not expect exactly.
* After calling yield(), current thread moved from Running state to Ready/Runnable state.

```
public static native void yield()
```
* Code Example
```
class MyThread extends Thread
{
   public void run(){
      for(int i=0;i<10;i++){
         System.out.println("Child Thread");
         Thread.yield();
      }
   }
}

class ThreadYieldDemo
{
    public static void main(String arg[]){
        MyThread t = new MyThread();
        t.start();
        for(int j=0;j<10;j++){
           System.out.println("Main Thread");
        }
    }
}

* Child thread always call yield() method because of that main thread will get change 
more number of time & chance of completing main thread first is high.
```
* In the above program, if we comment yield() method then both thread will be executed simultaneously & we can not expect which thread will complete first.
* Some platforms won't provide proper support for yield() method.

#### join() method ####
* Purpose : If a thread wants to wait until completing some other thread then we should go for join() method.
For example, if a thread t1 wants to wait until completing t2, then t1 has to call `t2.join()`.
* If t1 executes t2.join() then immediately t1 will be entered into waiting state until t2 completes.
* Once t2 completes then t1 can continue its execution.

```
Wedding Venue fixing (t1)~~~~~~~
Wedding card printing(t2)~~~~~~~t1.join()~~~~~
Wedding card distribution(t3)~~~~~~~t2.join()~~~~
```
Wedding card printing thread(t2) has to wait until venue fixing thread(t1) completion. Hence t2 has to call t1.join().
Wedding card distribution thread(t3) has to wait until wedding card printing thread(t2) completion. Hence t3 has to call t2.join().
* There are three overloaded join() methods.

          1. public final void join() throws InterruptedException
          2. public final void join(long ms) throws InterruptedException
          3. public final void join(long ms, int ns) throws InterruptedException

* Every join() method throws InterruptedException which is checked exception. Hence compulsory we should handle this exception either by using try-catch or by throws keyword.

**Case-1 :** Waiting of main thread until completing child thread

```
class MyThread extends Thread
{
   public void run(){
      for(int i=0;i<10;i++){
         System.out.println("Child Thread");
         try{
           Thread.sleep();
         }catch(InterruptedException e){}
      }
   }
}

class ThreadJoinDemo
{
    public static void main(String arg[]) throws InterruptedException {
        MyThread t = new MyThread();
        t.start();
        t.join();
        for(int j=0;j<10;j++){
           System.out.println("Main Thread");
        }
    }
}

* Main thread calls join() on Child thread object, hence main thread will wait until completing child thread.
```
* If we comment join() then both main & child threads will be executed simultaneously & we can not expect exact output.

**Case-2 :** Waiting of child thread until completing main thread

```
class MyThread extends Thread
{
   static Thread mt;
   public void run(){
      try{
           mt.join();
      }catch(InterruptedException e){}
      for(int i=0;i<10;i++){
         System.out.println("Child Thread");   
      }
   }
}

class ThreadJoinDemo
{
    public static void main(String arg[]) throws InterruptedException {
        MyThread mt = Thread.currentThread();
        MyThread t = new MyThread();
        t.start();
        for(int j=0;j<10;j++){
           System.out.println("Main Thread");
           Thread.sleep();
        }
    }
}
Output : 
```
* In the above example, child thread calls join() on main thread object, hence child thread has to wait until completing main thread.

**Case-3 :**
* If main thread calls join() on child thread object & child thread calls join on main thread object, then both threads will wait forever & the program will be pause/stuck.
* This is something like deadlock.

**Case-4 :** Thread call join() on same thread
* If a thread calls join() method on the same thread itself, then the program will be stuck. Like deadlock.
* Thread has to wait infinite amount of time.

```
class Test
{
    public static void main(String arg[]) throws InterruptedException {
        Thread.currentThread().join();
    }
}
```

#### sleep() method ####
* If a thread don't want to perform any operation for a particular amount of time, then we should go for sleep() method.

         1. public static native void sleep(long ms) throws InterruptedException
         2. public static void sleep(long ms, int ns) throws InterruptedException

* Every sleep() method throws InterruptedException which is checked exception. Hence whenever we are using sleep() compulsory we should handle either by try-catch or by throws keyword.

**How a thread can interrupt another thread**
* A thread can interrupt a sleeping thread or waiting thread by using interrupt() method of Thread class.

        1. public void interrupt()

```
class MyThread extends Thread
{
   public void run(){
      try{
          for(int i=0;i<10;i++){
             System.out.println("I am Lazy Thread");
             Thread.sleep(2000);
          }
      }catch(InterruptedException e){
         System.out.println("I got interrupted");
      }
   }
}

class ThreadInterrupDemo
{
    public static void main(String arg[]) throws InterruptedException {
        MyThread t = new MyThread();
        t.start();
        t.interrupt();
        System.out.println("End of Main Thread");
    }
}
Output : 
End of Main Thread
I am Lazy Thread
I got interrupted
```
* In the above program, Main thread interrupts child thread.

* Whenever we are calling interrupt() method, if the target thread not in sleeping state or waiting state then there is no impact of interrupt call immediately.
* Interrupt call will wait until target thread entered into sleeping or waiting state.
* If the target thread entered into sleeping or waiting state then immediately interrupt call will interrupt the target thread.
* If the target thread never entered into sleeping or waiting state in its lifetime, then there is no impact of interrupt call. This is the only case where interrupt call will be wasted.

```
class MyThread extends Thread
{
   public void run(){
      for(int i=0;i<5000;i++){
          System.out.println("I am Lazy Thread");
          Thread.sleep(2000);
      }
      System.out.println("I am going into sleeping state");
      try{
          Thread.sleep(2000);
      }catch(InterruptedException e){
          System.out.println("I got interrupted");
      }
   }
}

class ThreadInterrupWaitDemo
{
    public static void main(String arg[]) throws InterruptedException {
        MyThread t = new MyThread();
        t.start();
        t.interrupt();
        System.out.println("End of Main Thread");
    }
}
Output : 
End of Main Thread
5000 times I am Lazy Thread
I am going into sleeping state
I got interrupted
```

* In the above example, interrupt call waited until child completes for loop 5000 times.

**Comparison table of yield(), join() & sleep()**

Property | yield() | join() | sleep()
-------- | -------- | -------- | --------
Purpose | Thread wants to pause its execution to give chance for remaining thread of same priority  | Thread wants to wait until completing some other thread | Thread don't want to perform any operation for a particular amount of time.
Is it overloaded? | NO | YES | YES
Is it final? | NO | YES | NO
Is it throws IE exception? | NO | YES | YES
Is it native method? | YES | NO | sleep(long ms)- native,  sleep(long ms, int ns)- non-native
Is it static? | YES | NO | YES

# Synchronization
* Synchronized is a `modifier` applicable only for methods & blocks but not for classes & variables.
* If multiple threads are trying to operated simultaneously on the same java object then there may be a chance of `data inconsistency` problem.
* To overcome this problem we should go for `synchronized` keyword.
* if a method or block declared as synchronized then at a time only one thread is allowed to execute that method or block on the given object so that data inconsistency problem will be resolved.
* Advantage : We can resolve data inconsistency problems.
* Dis-Advantage : It increases waiting time of threads & creates performance problems. Hence if there is no specific requirement then it is not recommended to use synchronized keyword.
* Internally synchronization concept is implemented by using lock. Every object in java has a unique lock.
* Whenever we are using synchronized keyword then only lock concept will come into picture.
* If a thread wants to execute synchronized method on the given object, first it has to get lock of that object. 
* Once thread got the lock then it is allowed to execute any synchronized method on that object.Once method execution completes automatically thread releases the lock.
* Acquiring & releasing lock internally takes care by JVM & programmer not responsible for this activity.

**Lock Concept Example*
```
class Test {
synch m1();
synch m2();
m3();

t1 came to execute m1() - start execution of m1()
t2 came to execute m1() - moves waiting state as t1 is executing
t3 came to execute m2() - moves waiting state as t1 is executing as lock is acquired by t1
t4 came to execute m3() - performs immediately
}
```
* While a thread executing synchronized method on the given object, the remaining threads are not allowed to execute any synchronized methods simultaneously on the same object.
* But remaining remaining threads are allowed to execute non synchronized methods simultaneously.
* Lock concept is implemented based on object but not based on method.

```
class Test{
    synchronized area{
       Whenever performing update operation or where state of object is changing.
    }
    non-synchronized area{
       Whenever performing read operation or where state of object is not changing.
    }
}

class ReservationSystem{
    synchronized bookTicket{
       //update operation
    }
    checkAvailability{
       //read operation
    }
}
```
**Synchronized Example-1**
```
class Display
{
   public synchronized void wish(String name){
      for(int i=0;i<5;i++){
          System.out.println("Good Morning :");
          try{
              Thread.sleep(2000);
          } catch(InterruptedException e){}
          System.out.println(name);
      }
   }
}

class MyThread extends Thread
{
   Display d;
   String name;
   MyThread(Display d, String name) {
       this.d = d;
       this.name = name;
   }
   public void run(){
     d.wish(name);
   }
}

class SynchronizedDemo
{
    public static void main(String arg[]) {
        Display d = new Display();
        MyThread t1 = new MyThread(d, "Dhoni");
        MyThread t2 = new MyThread(d, "YuvRaj");
        t1.start();
        t2.start();
    }
}
Output : Until one thread completes execution other thread has to wait.
Good Morning :YuvRaj 10 times
Good Morning :Dhoni 10 times
```
* On Display object, t1 call wish() method by passing Dhoni as argument and on the same object t2 call wish() method by passing YuvRaj as argument.
* If we are not declaring wish() method as `synchronized` then both threads will be executed simultaneously and hence we will get irregular output. Like Good Morning :Good Morning :YuvRaj
* If we declare wish() method as `synchronized` then at a time only one thread is allowed execute wish() method on a given Display object. Hence we will get regular output.

**Case Study**

```
Display d1 = new Display();
Display d2 = new Display();
MyThread t1 = new MyThread(d1, "Dhoni");
MyThread t2 = new MyThread(d2, "YuvRaj");
t1.start();
t2.start();
```
* Even though wish() method is synchronized, we will get irregular output. Because threads are operating on different java objects.
* Conclusion : If multiple threads operating on same java object then synchronization is required.
* If multiple threads are operating on multiple java objects then synchronization is not required.

**Class Level Lock**
* Every class in java has a unique which is nothing but class level lock.
* If a thread wants to execute a `static synchronized` method then thread required class level lock.
* Once thread got class level lock then it is allowed execute any static synchronized method of that class.
* Once method execution completes, automatically thread releases the lock.

```
public static synchronized void wish(String name)
```

* While a thread executing static synchronized method the remaining threads are not allowed to execute static synchronized method of that class simultaneously. But remaining thread are allowed to execute the following method simultaneously.

     1. normal static method()
     2. synchronized instance method()
     3. normal instance method()

```
class Test {
static synchronized m1();
static synchronized m2();
static m3();
synchronized m4();
m5();

t1 came to execute m1() - Got class level lock & start execution of m1()
t2 came to execute m1() - Could not get the class level lock moves waiting state as t1 is executing
t3 came to execute m2() - Could not get the class level lock moves waiting state as t1 is executing
t4 came to execute m3() - start execution of m3(), doesn't require lock
t5 came to execute m4() - Got object level lock & start execution of m4()
t6 came to execute m4() - start execution of m5(), doesn't require lock
}
```

**Synchronized Example-2**
```
class Display
{
   public synchronized void displayInt(String name){
      for(int i=0;i<=10;i++){
          System.out.println(i);
          try{
              Thread.sleep(2000);
          } catch(InterruptedException e){}
      }
   }
   public synchronized void displayChar(String name){
      for(int i=65;i<=75;i++){
          System.out.println((char)i);
          try{
              Thread.sleep(2000);
          } catch(InterruptedException e){}
      }
   }
}

class MyThreadInt extends Thread
{
   Display d;
   MyThreadInt(Display d) {
       this.d = d;
   }
   public void run(){
     d.displayInt();
   }
}
class MyThreadChar extends Thread
{
   Display d;
   MyThreadChar(Display d) {
       this.d = d;
   }
   public void run(){
     d.displayChar();
   }
}

class SynchronizedIntCharDemo
{
    public static void main(String arg[]) {
        Display d = new Display();
        MyThreadInt t1 = new MyThreadInt(d);
        MyThreadChar t2 = new MyThreadChar(d);
        t1.start();
        t2.start();
    }
}
Output : produce proper regular output
```
* Since Display has single object & both thread is executing simultaneously, hence whichever thread got the lock first will complete the execution & other thread will wait, because of same object & synchronized method.
* On the same Display object, One thread is calling displayInt() & other thread is calling displayChar()
* If displayXXX() method is not synchronized, then output will be irregular.

### Synchronized Block ###
* If very few lines of code require synchronization then it is not recommended to declare entire method as synchronized.
* We have to enclose those few lines of the code by using synchronized block.
* The main `advantage` of synchronized block over synchronized method is , it reduces waiting time of threads and improves performance of the system/application.
* We can declare synchronized block as follows

1. To get lock of current object
```
synchronized(this){
//statement
}
* If a thread got lock of current object then only it is allowed to execute
```
2. To get lock of particular object 'b'
```
synchronized(b){
//statement
}
* If a thread got lock of particular object 'b' then only it is allowed to execute
```
3. To get lock of class level
```
synchronized(Display.class){
//statement
}
* If a thread got lock of 'Display' class then only it is allowed to execute
```
**Synchronized Block Example**
```
class Display
{
   public void wish(String name){
   ;;;;;;;;;; //1000 lines of code
      synchronized(this) {
          for(int i=0;i<5;i++){
              System.out.println("Good Morning :");
              try{
                  Thread.sleep(2000);
              } catch(InterruptedException e){}
              System.out.println(name);
          }
      }
   ;;;;;;;;;; //1000 lines of code
   }
}

class MyThread extends Thread
{
   Display d;
   String name;
   MyThread(Display d, String name) {
       this.d = d;
       this.name = name;
   }
   public void run(){
     d.wish(name);
   }
}

class SynchronizedDemo
{
    public static void main(String arg[]) {
        Display d = new Display();
        MyThread t1 = new MyThread(d, "Dhoni");
        MyThread t2 = new MyThread(d, "YuvRaj");
        t1.start();
        t2.start();
    }
}
Output : Only synchronized block section has to be executed by single thread at a time, but other code can be executed by multiple thread.
Good Morning :YuvRaj 10 times
Good Morning :Dhoni 10 times
```
* Lock concept applicable for object types & class types but not for primitives. Hence we can not pass primitive type as argument to synchronized block. Otherwise we will get compile time error saying unexpected type , found int, required reference.

**FAQs regarding synchronization**
***

* What is synchronized keyword, where we can apply?
* Explain advantage of synchronized keyword.
* Explain dis-advantage of synchronized keyword.
* What is race condition?
If multiple threads are operating simultaneously on same java object then there may be a chance of data inconsistency problem. This is called `Race Condition`. We can overcome this problem by using synchronized keyword.
* What is object lock & when it is required?
* What is class level lock & when it is required?
* What is difference between class level lock & object level lock?
* While a thread executing synchronized method on given object, is remaining threads are allowed any other synchronized method simultaneously on the same object? [**NO**]
* What is synchronized block?
* How to declare synchronized block to get lock of current object, class level lock?
* What is the advantage of synchronized block over synchronized method?
* Is a thread can acquire multiple locks simultaneously?[**YES**, from different object]
```
class X {
   public synchronized void m1() {
         //Here thread has lock of X object.
       Y y = new Y();
       synchronized(y) {
           //Here thread has lock of X & Y object.
           Z z = new Z();
           synchronized(z) {           
               //Here thread has lock of X , Y & Z object.           
           }
       }
  }
}
* Thread can acquire multiple locks simultaneously but of-course from different objects.
```
* What is synchronized statement? [Interview people created terminology]
The statements present in synchronized method & synchronized blocked are called synchronized statements.

**Green Thread Model**
* The thread which is managed completely by JVM without taking underlying OS support is called Green Thread.
* Very few operating systems like Sun Solaris provide support for Green Thread Model.
* Anyways Green Thread Model is deprecated & not recommended to use.

**Native OS Model**
* The thread which is managed by the JVM with the help of underlying OS, is called Native OS Model.
* All windows based operating systems provide support for Native OS Model.

**How to Stop a Thread**
* We can stop a thread execution by using stop() method of Thread Class.

        1. public void stop()

* If we call stop() method then immediately the thread will enter into Dead State.
* Anyways stop() method is deprecated & not recommended to use.

**How to Suspend & Resume of a Thread**
* We can suspend a thread by using suspend() method of Thread Class then immediately the thread will be entered into suspended state.
* We can resume a suspended thread by using resume() method of Thread Class then suspended thread can continue its execution.

        1. public void suspend()
        2. public void resume()

* Anyways these methods are deprecated & not recommended to use.



# InterThread Communication

# DeadLock

# Daemon Thread

# MultiThreading Enhancements  