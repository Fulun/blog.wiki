#### Define of Atomicity
- An incorrect piece of lore that is often repeated in Java threading discussions is, "Atomic
operations do not need to be synchronized."
- An _**atomic operation**_ is one that cannot be
interrupted by the thread scheduler; if the operation begins, then it will run to completion
before the possibility of a context switch.
- Relying on atomicity is tricky and dangerous.
- Atomicity applies to "simple operations" on primitive types except for **longs** and **doubles**.(原子性适用于基本类型的简单操作，除了longs and doubles.//因为long和double操作大于32位，JVM作读写时，采用两个32位的操作。)
- However, you do get atomicity (for simple assignments and returns) **if you use the volatile**
**keyword when defining a long or double variable**.
- Atomic operations are thus not interruptible by the threading mechanism. 
#### Define of visibility
- On multiprocessor systems (which are now appearing in the form of multicore processors—
multiple CPUs on a single chip), visibility rather than atomicity is much more of an issue
than on single-processor systems. Changes made by one task, even if they’re atomic in the
sense of not being interruptible, might not be visible to other tasks (the changes might be
temporarily stored in a local processor cache, for example), so different tasks will have a
different view of the application’s state. The synchronization mechanism, on the other hand,
forces changes by one task on a multiprocessor system to be visible across the application.
Without synchronization, it’s indeterminate when changes become visible.\
在多处理器系统上，相对于单处理器系统而言，可视性比原子性问题多得多。一个任务做出了修改，即使在不中断的意义上讲是原子性的，对其他任务也可能是不可视的（例如，修改只是临时性的存储在本地处理器的缓冲中），因此不同的任务对应用的状态有不同的视图。另外一方面，同步机制强制在多处理器系统中，一个任务做出的修改必须在应用中是可视的。如果没有同步机制，那么修改可视将不确定。
- The **volatile** keyword also ensures visibility across the application. If you declare a field to be
volatile, this means that as soon as a write occurs for that field, all reads will see the change.
This is true even if local caches are involved—volatile fields are immediately written through
to main memory, and reads occur from main memory（读操作是从主存读的）.
- It’s important to understand that **atomicity and volatility are distinct concepts**. An atomic
operation on a non-volatile field will not necessarily be flushed to main memory, and so
another task that reads that field will not necessarily see the new value. If multiple tasks are
accessing a field, that field should be volatile; otherwise, the field should only be accessed
via synchronization. **Synchronization also causes flushing to main memory**（同步操作会出触发刷新到主存）, so if a field is
completely guarded by synchronized methods or blocks, it is not necessary to make it
volatile
- volatile doesn’t work when the value of a field depends on its previous value (such as
incrementing a counter), nor does it work on fields whose values are constrained by the
values of other fields, such as the **lower** and **upper** bound of a **Range** class which must
obey the constraint lower <= upper.（后半句没有太看懂）
- It’s typically only safe to use volatile instead of synchronized if the class has only one
mutable field. Again, your first choice should be to use the synchronized keyword—that’s
the safest approach, and trying to do anything else is risky
- i++ 和 i+=3 操作在Java中是非原子操作。Each instruction produces a "get" and a "put," with instructions in between. So in between getting and putting, another task could modify the field, and thus the operations are not atomic.
```Java
public class SerialNumberGenerator {
private static volatile int serialNumber = 0;
public static int nextSerialNumber() {
return serialNumber++; // Not thread-safe
}
} ///:~
```
As noted before, however, a Java increment is not atomic and involves both a read and a write, so
there’s room for threading problems even in such a simple operation. As you shall see,
volatility isn’t actually the issue here; the real problem is that nextSerialNumber( )
accesses a shared, mutable value without synchronizing.
<br><br>
The serialNumber field is **volatile** because it is possible for each thread to have a local
stack and maintain copies of some variables there. **If you define a variable as volatile, it tells**
**the compiler not to do any optimizations that would remove reads and writes(移除任何读写操作的优化) that keep the**
**field in exact synchronization with the local data in the threads.** In effect, reads and writes go
directly to memory, and are not cached, **volatile also restricts compiler reordering of**
**accesses during optimization**. However, volatile doesn’t affect the fact that an increment
isn’t an atomic operation.
<br><br>
Basically, you should make a field volatile if that field could be simultaneously accessed by
multiple tasks, and at least one of those accesses is a write. **For example, a field that is used**
**as a flag to stop a task must be declared volatile; otherwise, that flag could be cached in a**
**register, and when you make changes to the flag from outside the task, the cached value**
**wouldn’t be changed and the task wouldn’t know it should stop.**
```Java
class CircularSet {
  private int[] array;
  private int len;
  private int index = 0;
  public CircularSet(int size) {
    array = new int[size];
    len = size;
    // Initialize to a value not produced
    // by the SerialNumberGenerator:
    for(int i = 0; i < size; i++)
      array[i] = -1;
  }
  public synchronized void add(int i) {
    array[index] = i;
    // Wrap index and write over old elements:
    index = ++index % len;
  }
  public synchronized boolean contains(int val) {
    for(int i = 0; i < len; i++)
      if(array[i] == val) return true;
    return false;
  }
}

public class SerialNumberChecker {
  private static final int SIZE = 10;
  private static CircularSet serials =
    new CircularSet(1000);
  private static ExecutorService exec =
    Executors.newCachedThreadPool();
  static class SerialChecker implements Runnable {
    public void run() {
      while(true) {
        int serial =
          SerialNumberGenerator.nextSerialNumber();
        if(serials.contains(serial)) {
          System.out.println("Duplicate: " + serial);
          System.exit(0);
        }
        serials.add(serial);
      }
    }
  }
  public static void main(String[] args) throws Exception {
    for(int i = 0; i < SIZE; i++)
      exec.execute(new SerialChecker());
    // Stop after n seconds if there's an argument:
    if(args.length > 0) {
      TimeUnit.SECONDS.sleep(new Integer(args[0]));
      System.out.println("No duplicates detected");
      System.exit(0);
    }
  }
} /* Output: (Sample)
Duplicate: 8468656
*///:~
```
1. System.exit(0);会退出程序，也就是说其他线程也会终止。若替换成break;则最终的“Duplicate:xx"会有10次之多。
2. **SerialNumberChecker** contains a **static CircularSet** that holds all the serial numbers
that have been produced, and a nested **SerialChecker** class that ensures the serial numbers
are unique. By creating multiple tasks to contend over serial numbers, you’ll discover that the
tasks eventually get a duplicate serial number, if you let it run long enough. To solve the
problem, add the **synchronized** keyword to **nextSerialNumber( )**.
<br><br>
The atomic operations that are supposed to be safe are the reading and assignment of
primitives. However, as seen in AtomicityTest.java, it’s still easily possible to use an
atomic operation that accesses your object while it’s in an unstable intermediate state.
Making assumptions about this issue is tricky and dangerous. The most sensible thing to do
is just to follow Brian’s Rule of Synchronization.
```Java
public class AtomicityTest implements Runnable {
  private int i = 0;
  public int getValue() { return i; }
  private synchronized void evenIncrement() { i++; i++; }
  public void run() {
    while(true)
      evenIncrement();
  }
  public static void main(String[] args) {
    ExecutorService exec = Executors.newCachedThreadPool();
    AtomicityTest at = new AtomicityTest();
    exec.execute(at);
    while(true) {
      int val = at.getValue();
      if(val % 2 != 0) {
        System.out.println(val);
        System.exit(0);
      }
    }
  }
} /* Output: (Sample)
191583767
*///:~
```
