- 继承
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

