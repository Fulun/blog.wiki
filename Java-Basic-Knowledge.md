- **继承**
    - 父类是final，则该类无法继承。
    - 子类构造函数默认调用父类的默认构造函数。如下所示：
        - 子类中也可以显示调用父类构造函数`super(5)`。
    ```Java
	public class FinalTest {
		public static void main(String[] args) {
			new B();
		}
	}
	
	class A {
		int input;
		public A () {
			System.out.println("A default construct");
		}
		public A(int input) {
			this.input = input;
			System.out.println("A construct with param");
		}
	}
	
	class B extends A {
		public B() {
			System.out.println("B construct");
		}
	} /* Output:
	A default construct
	B construct
	*///:~
    ```
    - static方法不能override。声明为public 和protected的方法可以复写。
***
- **final关键字 [reference](https://stackoverflow.com/questions/15655012/how-does-the-final-keyword-in-java-work-i-can-still-modify-an-object?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)**
    - A final **class** cannot be subclassed.
    - A final **method** cannot be overridden by subclasses.
    - A final **variable** can only be initialized once.
    ```Java
	public class FinalTest {
		private final List<String> foo;
		  public FinalTest()
		  {
		      foo = new ArrayList<String>();
		      foo.add("foo"); // Modification-1
		  }
		  public static void main(String[] args) 
		  {
			  FinalTest t = new FinalTest();
		      t.foo.add("bar"); // Modification-2
		      System.out.println("print - " + t.foo);
		  }
	}
    ```
    final变量foo一次初始化完成后，不能在再指向其他的对象。\
    final内容是可以改变的。\
    **final** methods can override. (Read this in grammatical way. This method is in a subclass)。子类从父类继承方法后再声明成final，则该子类的这个方法不能被儿子复写了。
