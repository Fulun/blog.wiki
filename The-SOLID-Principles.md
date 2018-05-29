**SOLID** is a mnemonic acronym for five principles of object oriented programming. These concepts have been around since at least the early 2000s and have truly stood the test of time.\
SOLID是面向对象编程的5条原则。这5条原则起源于2000年早些时候，这些年来经受住了时间的考验。
***
#### S is for Single Responsibility Principle
The single responsibility principle (SRP) asserts that a class or module should do one thing only. Now, this is kind of subjective, so the principle is reinforced with the heuristic that **the class or module should have only one reason to change**.\
通说一些的说法：类或者模块应该只做一件事情。“装逼”的说法：类或者模块应该只因为一个原因改变。

By way of counter-example, consider a class that opens a connection to the database, pulls out some table data, and writes the data to a file. This class has multiple reasons to change: adoption of a new database, modified file output format, deciding to use an ORM, etc.  In terms of the SRP, we'd say that this class is doing too much.\
举个反例，假设有这样一个类：建立到数据库的连接, 从数据库获取table数据。同时需要写数据到文件。这个类就可能因为多个原因变化：比如数据库变更从sybase切换到oracle；写入文件的格式变更plain text ->二进制流；再比如采用Hibernate ORM（Object/relational mapping）
***
#### O is for Open/Closed Principle
[REF](http://joelabrahamsson.com/a-simple-example-of-the-openclosed-principle/) Let’s begin with a short summary of what the Open/Closed Principle is. It’s a principle for object oriented design first described by Bertrand Meyer that says that “_software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification_”.\
开闭原则是说 **We should strive to write code that doesn’t have to be changed every time the requirements change**.
```Java
interface Shape {
	double area();
}

class Rectangle implements Shape {
	private double hight;
	private double length;

	public Rectangle(double hight, double length) {
		this.hight = hight;
		this.length = length;
	}

	@Override
	public double area() {
		return hight * length;
	}
}

class Circle implements Shape {
	private double radius;

	public Circle(double r) {
		radius = r;
	}

	@Override
	public double area() {
		return radius * radius * Math.PI;
	}

}

public class AreaCalculator {
	public static double areaCalc(Shape[] shapes) {
		double area = 0;
		for (Shape shape : shapes) {
			area += shape.area();
		}
		return area;
	}
}
```
开闭原则对于修改是关闭的，但是可以扩展。举个例子：\
A great example of this in real life is sitting in your pocket in the form of a smartphone. All such phones have app stores and these app stores let you extend the base functionality of the phone. Sure, it ships with the basics: camera operation, actual calls, text messages, etc. But via the app store, you can extend the phone's capabilities to allow you to manage your todo list, play inane video games, and even serve as a flashlight or wireless access point.
***
#### L is for Liskov Substitution Principle
Liskov Substitution Principle. As per LSP, _functions that use references to the base classes must be able to use objects of derived class without knowing it_.\
用基类的地方，一定可以用子类替换。初看这不是废话吗？\
[Ref](https://www.zhihu.com/question/27191817) 里氏替换原则有至少以下两种含义：\
1. 里氏替换原则是针对继承而言的，如果继承是为了实现代码重用，也就是为了共享方法，那么共享的父类方法就应该保持不变，不能被子类重新定义。子类只能通过新添加方法来扩展功能，父类和子类都可以实例化，而子类继承的方法和父类是一样的，父类调用方法的地方，子类也可以调用同一个继承得来的，逻辑和父类一致的方法，这时用子类对象将父类对象替换掉时，当然逻辑一致，相安无事。\
2. 如果继承的目的是为了多态，而多态的前提就是子类覆盖并重新定义父类的方法，为了符合LSP，我们应该将父类定义为抽象类，并定义抽象方法，让子类重新定义这些方法，当父类是抽象类时，父类就是不能实例化，所以也不存在可实例化的父类对象在程序里。也就不存在子类替换父类实例时逻辑不一致的可能。\
不符合LSP的最常见的情况是，父类和子类都是可实例化的非抽象类，且父类的方法被子类重新定义，这一类的实现继承会造成父类和子类间的强耦合，也就是实际上并不相关的属性和方法牵强附会在一起，不利于程序扩展和维护。\
**如何符合LSP？总结一句话 —— 就是尽量不要从可实例化的父类中继承，而是要使用基于抽象类和接口的继承。**

