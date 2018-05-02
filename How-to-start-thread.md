- 方法1：使用Thread.start方法
```Java
public class LiftOff implements Runnable
{
	protected int countDown = 10; // Default
	private static int taskCount = 0;
	private final int id = taskCount++;
	public LiftOff() {}
	public LiftOff(int countDown) {
		this.countDown = countDown;
	}
	public String status() {
		return "#" + id + "(" + (countDown > 0 ? countDown : "Liftoff!")
				+ "), ";
	}
	public void run() {
		while (countDown-- > 0) {
			System.out.print(status());
			Thread.yield();
		}
	}
	public static void main(String[] args) {
		Thread t = new Thread(new LiftOff());
		t.start();
	}
}/*
#0(9), #0(8), #0(7), #0(6), #0(5), #0(4), #0(3), #0(2), #0(1), #0(Liftoff!),
*///~
```
- 方法2 Using Executors
    - **Executors.newCachedThreadPool()**\
    Very often, a single Executor can be used to create and manage all the tasks in your system.\
    经常，一个executor就可以创建和管理所有的任务。\
    The call to shutdown( ) prevents new tasks from being submitted to that Executor. The
current thread (in this case, the one driving main( )) will continue to run all tasks submitted
before shutdown( ) was called. The program will exit as soon as all the tasks in the
Executor finish.\
    对shutdown的调用阻止新的任务被提交给这个executor。当前的main()线程将会在shutdown调用之前，执行完成已经提交的所有任务。 
    ```Java
	public static void main(String[] args) {
		ExecutorService exec = Executors.newCachedThreadPool();
		for (int i = 0; i < 5; i++) {
			exec.execute(new LiftOff());
		}
		exec.shutdown();
	}
    ```
    - **使用Executors.newSingleThreadExecutor()和Executors.newFixedThreadPool()**\
    1. With the **FixedThreadPool**, you do expensive thread allocation once, up front, and you thus limit the number of threads. 
   2. Note that in any of the thread pools, existing threads are automatically reused when possible.(在任何线程池中，现有线程都会在可能的情况下，都会被自动复用)
   3. A **CachedThreadPool** will generally create as many threads as it needs during the execution of a program and then will stop creating new threads as it recycles the old ones, so it’s a reasonable first choice as an Executor. //会尽可能多的创建线程，直到旧的线程可以被利用。
   4. If more than one task is submitted to a SingleThreadExecutor, the tasks will be queued and each task will run to completion before the next task is begun, all using the same thread.
- 带返回值的Runable\
A **Runnable** is a separate task that performs work, but it doesn’t return a value. If you want
the task to produce a value when it’s done, you can implement the **Callable** interface rather
than the **Runnable** interface.
    ```Java
	public class CallableDemo implements Callable<String> {
		private int id = 0;
		public CallableDemo(int idNum) {
			this.id = idNum;
		}
		@Override
		public String call() throws Exception {
			return "the result is " + String.valueOf(id);
		}
		public static void main(String[] args) {
			ExecutorService exec = Executors.newCachedThreadPool();
			List<Future<String>> lFutures = new ArrayList<Future<String>>();
			for (int i = 0; i < 10; i++) {
				lFutures.add(exec.submit(new CallableDemo(i)));
			}
			for (Future<String> future : lFutures) {
				try {
					// get() blocks until completion: 若任务没有完成则阻塞等待
					System.out.println(future.get());
				} catch (InterruptedException e) {
					System.out.println(e);
				} catch (ExecutionException e) {
					System.out.println(e);
				} finally {
					exec.shutdown();
				}
			}
		}
	}
    ````
    1. The **submit**( ) method produces a **Future** object, parameterized for the particular type of
result returned by the Callable. **You can query the Future with isDone( ) to see if it has**
**completed**. 
    2. When the task is completed and has a result, you can call get( ) to fetch the
result. You can simply call get( ) without checking isDone( ), **in which case get( ) will block**
**until the result is ready**. 
    3. You can also call get( ) **with a timeout, or isDone( ) to see** if the task has completed, before trying to call get( ) to fetch the result.
- 方法4 继承自Thread
```Java
public class ExtendsThread extends Thread {
	private static int threadCount = 0;
	private int countDown = 5;

	public ExtendsThread() {
		super(Integer.toString(threadCount++)); // 注意如何将Integer转换为string
		start();  //自启动
	}

	@Override
	public void run() {
		while (countDown > 0) {
			System.out.print(this);
			countDown--;
		}
	}

	@Override
	public String toString() {
		return "#" + getName() + "(" + countDown + "), "; // Thread有getName方法。
	}

	public static void main(String[] args) {
		for (int i = 0; i < 1; i++)
			new ExtendsThread();
	}
}
```
- Demon thread\
A "daemon" thread is intended to provide a general service in the background as long as the program is running, but is not part of the essence of the program. Thus, when all of the non-daemon threads complete, the program is terminated, killing all daemon threads in the process.

