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

