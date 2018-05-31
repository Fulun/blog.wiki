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
Liskov Substitution Principle. As per LSP, _functions that use references to the base classes must be able to use objects of derived class without knowing it_.
用基类的地方，一定可以用子类替换。初看这不是废话吗？\
[Ref](https://www.zhihu.com/question/27191817) 里氏替换原则有至少以下两种含义：\
1. 里氏替换原则是针对继承而言的，如果继承是为了实现代码重用，也就是为了共享方法，那么共享的父类方法就应该保持不变，不能被子类重新定义。子类只能通过新添加方法来扩展功能，父类和子类都可以实例化，而子类继承的方法和父类是一样的，父类调用方法的地方，子类也可以调用同一个继承得来的，逻辑和父类一致的方法，这时用子类对象将父类对象替换掉时，当然逻辑一致，相安无事。\
2. 如果继承的目的是为了多态，而多态的前提就是子类覆盖并重新定义父类的方法，为了符合LSP，我们应该将父类定义为抽象类，并定义抽象方法，让子类重新定义这些方法，当父类是抽象类时，父类就是不能实例化，所以也不存在可实例化的父类对象在程序里。也就不存在子类替换父类实例时逻辑不一致的可能。\
不符合LSP的最常见的情况是，父类和子类都是可实例化的非抽象类，且父类的方法被子类重新定义，这一类的实现继承会造成父类和子类间的强耦合，也就是实际上并不相关的属性和方法牵强附会在一起，不利于程序扩展和维护。\
**如何符合LSP？总结一句话 —— 就是尽量不要从可实例化的父类中继承，而是要使用基于抽象类和接口的继承。**
***
#### I is for Interface Segregation Principle
define: Clients should not be forced to depend upon interfaces that they don’t use\
“接口隔离”原则要求客户端不应该被迫去实现他们不使用的接口。“胖接口”可以按照功能分解为多个不用的子接口，不同的子接口服务于不同的客户端。\
客户端不应该依赖它不需要的接口。\
那依赖什么呢？依赖它所需要的接口，客户端需要什么接口就提供什么接口，把不需要的接口剔除，那就需要对接口进行细化，保证其纯洁性。再通俗的说，就是要建立单一接口，不需要建立臃肿庞大的接口。\
下边是一个违法“接口隔离”职责的例子。我们有一个Manager类，这个Manager类用来表示管理工人（workers）的自然人。工人有两种：一般水平的工人和高效的技工。这两种类型的工人工作的同时，他们需要每天吃法。于是我们定义了如下所示的这样一个IWorker接口。但是随着AI技术的方法，机器人进入了公司，这家伙只干活不吃饭。实现机器人的类，一方面需要实现原有的Iworker接口，因为他们需要工作，另外一方面它们有不需要实现这个接口，因为机器人不需要吃法。这就是为什么Iworker接口是一个polluted interface。
如果我们保持现有的设计，robot类不得不实现eat方法，产生不期望的效果（比如说就餐人数报多了。）
```Java
interface IWorker {
	public void work();
	public void eat();
}
class Worker implements IWorker{
	public void work() {
		// ....working
	}
	public void eat() {
		// ...... eating in launch break
	}
}
class SuperWorker implements IWorker{
	public void work() {
		//.... working much more
	}
	public void eat() {
		//.... eating in launch break
	}
}
class Manager {
	IWorker worker;
	public void setWorker(IWorker w) {
		worker=w;
	}
	public void manage() {
		worker.work();
	}
}
```
按照“接口隔离的原则，一个灵活的设计不应该包含污染的接口。上述的这种接口设计可以被分解为两个不同的接口。
```Java
interface IWorkable {
	public void work();
}
interface IFeedable{
	public void eat();
}
class Worker implements IWorkable, IFeedable{
	public void work() {
		// ....working
	}
	public void eat() {
		//.... eating in launch break
	}
}
class Robot implements IWorkable{
	public void work() {
		// ....working
	}
}
class SuperWorker implements IWorkable, IFeedable{
	public void work() {
		//.... working much more
	}
	public void eat() {
		//.... eating in launch break
	}
}
class Manager {
	IWorkable worker;
	public void setWorker(IWorkable w) {
		worker=w;
	}
	public void manage() {
		worker.work();
	}
}
```
已经被污染了的接口，尽量去修改，保证一个接口只服务于一个子模块或者业务逻辑。若变更的风险较大，则采用适配器模式进行转化处理。
接口隔离原则和其他的设计原则一样，都是需要花费较多的时间和精力来进行设计和筹划，但是它带来了设计的灵活性，让你在业务人员在提出“无理”要求的时候可以轻松应付。贯彻使用接口隔离原则最好的方法就是一个接口一个方法，保证绝对符合接口隔离原则（有可能不符合单一职责原则），但你会采用吗？！不会，除非你是疯子！\
接口的设计粒度是越小系统越灵活，这是不争的事实，但是这就带来的结构的复杂化，开发难度增加，维护性降低，这不是一个项目或产品所期望看到的，所有接口设计一定要注意适度，适度的“度”怎么来判断的呢？\
答案是根据经验和常识决定接口的粒度大小，接口粒度太小，导致接口数据剧增，开发人员呛死在接口的海洋里；接口粒度太大，灵活性降低，无法提供定制服务，给整体项目带来无法预计的风险。
- 接口隔离和职责单一原则的区别\
ISP原则将大接口分解成小的、具体的接口，以至于客户端只需要知道他们感兴趣的方法。听起来像是将SRP（solid responsible principle）应用于接口就可以了。毕竟如果一个接口只负责一类事情，那么那就不不需要进一步划分了？\
**SRP**是说一个模块只应该有一个单一的职责。\
**ISP**告诉我们，你不应该被强迫处理实际不需要的东西。这有点类似于“你想要一个香蕉，实际呢，你得到了拿着香蕉的大星星和整个丛林”\
我认为二者实际是对同一观点的不同看法。SRP聚焦于从设计者的角度出发看问题， 而ISP更侧重于从client的角度考虑。\
**相同点**：SRP和ISP可以最终归结为相同的事情。从实现的角度出发，二者都需要将类或者接口分解。\
**不同点**：违反了SRP原则，对整个设计架构，产生更多的负面影响。“低内聚，高耦合“导致维护成本上升，代码不能复用。SRP对“对象”的构成要素从“结构”和“行为”上都有影响。重构违法SRP的类需要更加深入的分析，需要从整体上研究构成对象的不同要素。\
而违法ISP原则，代码可读性会差一些。相比较违法SRP，代码的可复用性和可维护性没有那么渣。而且，重构遵循ISP原则，看起来只对对象的“结构”有影响。
***
#### D is for Dependency Inversion
The principle states:
> A. High-level modules should not depend on low-level modules. Both should depend on abstractions.\
B. Abstractions should not depend on details. Details should depend on abstractions.

上层模块不应该依赖底层模块，两者都应该依赖抽象。\
抽象不应该依赖细节, 细节应该依赖抽象。


