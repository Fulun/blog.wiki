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



