- **原子性atomic**\
it is atomic, which means that simple operations like assignment and value return
happen without the possibility of interruption, so you can’t see the field in an intermediate
state in the midst of those simple operations
- **资源共享冲突**
```Java
abstract class IntGenerator {
	private volatile boolean cancel = false;
	public abstract int next();
	public boolean isCancel() {
		return cancel;
	}
	public void setCancel(boolean cancel) {
		this.cancel = cancel;
	}
}

class EvenChecker implements Runnable {
	private IntGenerator generator = null;

	public EvenChecker(IntGenerator intGenerator) {
		generator = intGenerator;
	}

	@Override
	public void run() {
		while (!generator.isCancel()) {
			int next = generator.next();
			if (!(next % 2 == 0)) {
				System.out.println(next + " is not even Number");
				generator.setCancel(true);
			}
		}
	}
}

public class ShareSourceExample {
	public static void main(String[] args) {
		IntGenerator intGenerator = new IntGenerator() {
			private int increment = 0;
			@Override
			public int next() {
				increment++;
				Thread.yield();
				increment++;
				return increment;
			}
		};
		ExecutorService exe = Executors.newCachedThreadPool();
		for (int i = 0; i < 5; i++) {
			exe.execute(new EvenChecker(intGenerator));
		}
		exe.shutdown();
	}
}
```
by making tasks depend on a nontask object, we eliminate the potential race condition.
- 解决共享冲突
 1. To solve the problem of thread collision, virtually all concurrency schemes _****serialize access to****_
_****shared resources****_. This means that only one task at a time is allowed to access the shared
resource. This is ordinarily accomplished by putting a clause around a piece of code that only
allows one task at a time to pass through that piece of code. Because this clause produces
_mutual exclusion_, a common name for such a mechanism is _mutex_.
2. If a task is in a call to one of the synchronized methods, all other tasks are blocked from entering any of the synchronized methods of that object until the first task returns from its call. 假设一个对象中有多个synchronized方法，一个线程访问某个方法，其他线程则不能访问这个对象任意一个synchronized方法。注意synchronized方法不能访问，非synchronized方法是可以的。
```Java
synchronized void f() { /* ... */ }
synchronized void g() { /* ... */ }
```
All objects automatically contain a single lock (also referred to as a monitor). When you call
any synchronized method, that object is locked and no other synchronized method of
that object can be called until the first one finishes and releases the lock. For the preceding
methods, if f( ) is called for an object by one task, a different task cannot call f( ) or g( ) for
the same object until f( ) is completed and releases the lock. Thus, there is a single lock that
is shared by all the synchronized methods of a particular object, and this lock can be used
to prevent object memory from being written by more than one task at a time.
<br><br>
**Note that** it’s especially important to make fields **private** when working with concurrency;
otherwise the synchronized keyword cannot prevent another task from accessing a field
directly, and thus producing collisions. //make fields private 非常重要，否则synchronized将不能阻止其他任务直接访问这个field
<br><br>
**One task may acquire an object’s lock multiple times**. This happens if one method calls a
second method on the same object, which in turn calls another method on the same object,
etc. The JVM keeps track of the number of times the object has been locked. If the object is
unlocked, it has a count of zero. As a task acquires the lock for the first time, the count goes
to one. Each time the same task acquires another lock on the same object, the count is
incremented. Naturally, multiple lock acquisition is only allowed for the task that acquired
the lock in the first place. Each time the task leaves a synchronized method, the count is
decremented, until the count goes to zero, releasing the lock entirely for use by other tasks.//任务可以获取一个对象的锁多次，比如说先调用一个synchronized方法，然后这个方法中又调用另外一个synchronized方法。jvm会跟踪这个次数，首先获取锁后+1，然后再调用synchronized又+1，离开synchronized方法次数-1，直至为0后释放对象锁。
<br><br>
There’s also a single lock per class (as part of the Class object for the class), so that
synchronized static methods can lock each other out from simultaneous access of static
data on a class-wide basis.//针对每个类也有一个锁（作为类的Class对象的一部分），所以synchronized static方法可以在类的范围内防止对static数据的访问。
<br><br>
颠覆了我的认识：对象锁只能锁对象，属于这个对象的多个synchronized方法，一旦其中一个被某个线程占用其他synchronized方法就不能访问了，但是这个类中的synchronized static 方法其他任务还是可以访问的，因为synchronized static 锁的是静态属性，跟你这个类不相干。
<br><br>
**Apply Brian’s Rule of Synchronization**\
_If you are writing a variable that might next be read by another thread, or reading a_
_variable that might have last been written by another thread, you must use_
_synchronization, and further, both the reader and the writer must synchronize using the_
_same monitor lock_\
如果你正在写一个变量，它可能接下来将被另一个线程读取，或者正在读取一个上一次已经被另一个线程写过的变量，那么你必须使用同步，并且，读写线程都必须用相同的监视器锁同步。
<br><br>
**If you have more than one method in your class that deals with the critical data, you must**
**synchronize all relevant methods.** If you synchronize only one of the methods, then the
others are free to ignore the object lock and can be called with impunity. This is an important
point: Every method that accesses a critical shared resource must be synchronized or it
won’t work right.\
有超过一个方法在处理临界数据，那么你必须同步所有相关的方法。
<br><br>
通过给next方法加synchronized来解决冲突
`public synchronized int next()`
- **显示的使用Lock锁**
```Java
public class MutexEvenGenerator extends IntGenerator {
	private int value = 0;
	private Lock lock = new ReentrantLock();
	@Override
	public int next() {
		lock.lock();
		try {
			value++;
			Thread.yield();
			value++;
			return value;
		} finally {
			lock.unlock();
		}
	}

	public static void main(String[] args) {
		ShareSourceExample.test(new MutexEvenGenerator());
	}
}
```
 Right after the call to lock( ), you must place
a try-finally statement with unlock( ) in the finally clause—this is the only way to
guarantee that the lock is always released. Note that the return statement must occur inside
the try clause to ensure that the unlock( ) doesn’t happen too early and expose the data to a
second task.
- 显示锁的使用场景\
with the synchronized
keyword, you can’t try and fail to acquire a lock, or try to acquire a lock for a certain amount
of time and then give up
```Java
public class AttemptLocking {
	private ReentrantLock lock = new ReentrantLock();

	public void untimed() {
		boolean captured = lock.tryLock();
		try {
			System.out.println("tryLock(): " + captured);
		} finally {
			if (captured)
				lock.unlock();
		}
	}

	public void timed() {
		boolean captured = false;
		try {
			captured = lock.tryLock(2, TimeUnit.SECONDS);
		} catch (InterruptedException e) {
			throw new RuntimeException(e);
		}
		try {
			System.out.println("tryLock(2, TimeUnit.SECONDS): " + captured);
		} finally {
			if (captured)
				lock.unlock();
		}
	}

	public static void main(String[] args) {
		final AttemptLocking al = new AttemptLocking();
		al.untimed(); // True -- lock is available
		al.timed(); // True -- lock is available
		// Now create a separate task to grab the lock:
		new Thread() {
			{
				setDaemon(true);
			}  //这种匿名类写法比较有意思。

			public void run() {
				al.lock.lock();
				System.out.println("acquired");
			}
		}.start();
		Thread.yield(); // Give the 2nd task a chance  yield可能不够，sleep最好
		al.untimed(); // False -- lock grabbed by task
		al.timed(); // False -- lock grabbed by task
	}
} /*
 * Output: tryLock(): true 
 * tryLock(2, TimeUnit.SECONDS): true 
 * acquired
 * tryLock(): false 
 * tryLock(2, TimeUnit.SECONDS): false
 */// :~
```
A ReentrantLock **allows you to try and fail to acquire the lock, so that if someone else**
**already has the lock, you can decide to go off and do something else rather than waiting until**
**it is free**, as you can see in the untimed( ) method. In timed( ), an attempt is made to
acquire the lock which can fail after 2 seconds (note the use of the Java SE5 TimeUnit class
to specify units). In main( ), a separate Thread is created as an anonymous class, and it
acquires the lock so that the untimed( ) and timed( ) methods have something to contend
with.
