- **Thread.UncaughtExceptionHandler**\
Thread.UncaughtExceptionHandler is a new interface in Java SE5; it allows you to attach an exception handler to each Thread object.**Thread.UncaughtExceptionHandler.uncaughtException()** is automatically called when that thread is about to die from an uncaught exception.
可以针对每个线程设置不同的exception handler。
```Java
class MyRunable implements Runnable {
	@Override
	public void run() {
		Thread currentThread = Thread.currentThread();
		System.out.println("runned by " + currentThread);
		System.out.println("get exception handler by"
				+ currentThread.getUncaughtExceptionHandler());
		throw new RuntimeException("this is exception"); // 运行时异常是不能捕获的。
	}
}

class MyUncauhtExceptionHandler implements Thread.UncaughtExceptionHandler {
	@Override
	public void uncaughtException(Thread t, Throwable e) {
		System.out.println("caught " + e);
	}
}

class MyThreadFactory implements ThreadFactory {
	@Override
	public Thread newThread(Runnable r) {
		Thread t = new Thread(r);
		System.out.println("create thread:" + t);
		t.setUncaughtExceptionHandler(new MyUncauhtExceptionHandler());
		System.out.println("set exception handler to"
				+ t.getUncaughtExceptionHandler());
		return t;
	}
}

public class ThreadExceptionHandler {
	public static void main(String[] args) {
		ExecutorService exec = Executors
				.newCachedThreadPool(new MyThreadFactory());
		exec.execute(new MyRunable());
		exec.shutdown();
	}
} /*
create thread:Thread[Thread-0,5,main]
set exception handler tothread.MyUncauhtExceptionHandler@5c647e05
runned by Thread[Thread-0,5,main]
get exception handler bythread.MyUncauhtExceptionHandler@5c647e05
caught java.lang.RuntimeException: this is exception
*///~
```
- **SettingDefaultHandle**\
The above example allows you to set the handler on a case-by-case basis. If you know that you’re going to use the same exception handler everywhere, an even simpler approach is to set the default uncaught exception handler, which sets a static field inside the Thread class
```Java
public class DefaultThreadExceptionHandler {
	public static void main(String[] args) {
		Thread.setDefaultUncaughtExceptionHandler(new MyUncauhtExceptionHandler());
		ExecutorService exec = Executors.newCachedThreadPool();
		exec.execute(new MyRunable());
		exec.shutdown();
	}
} /*
runned by Thread[pool-1-thread-1,5,main]
get exception handler by java.lang.ThreadGroup[name=main,maxpri=10]
caught java.lang.RuntimeException: this is exception
*///~
```
This handler is only called if there is no per-thread uncaught exception handler. The system
checks for a per-thread version, and if it doesn’t find one it checks to see if the thread group
specializes its **uncaughtException()** method; if not, it calls the
**defaultUncaughtExceptionHandler**.\
先看这个线程有没有指定handler，若没有则看线程组是否指定uncaughtException方法，还是没有最后才看是否指定defaultUncaughtExceptionHandler。

