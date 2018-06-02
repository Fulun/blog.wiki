#### D is for Dependency Inversion [Ref](https://springframework.guru/principles-of-object-oriented-design/dependency-inversion-principle/)
The principle states:
>A. High-level modules should not depend on low-level modules. Both should depend on abstractions.
B. Abstractions should not depend on details. Details should depend on abstractions.

上层模块不应该依赖底层模块，两者都应该依赖抽象; 抽象不应该依赖细节, 细节应该依赖抽象。
[[images/Dependency Inversion.png]]

In the figure above, without Dependency Inversion Principle, Object A in Package A refers Object B in Package B. With Dependency Inversion Principle, an Interface A is introduced as an abstraction in Package A. Object A now refers Interface A and Object B inherits from Interface A. What the principle has done is:
>1. Both Object A and Object B now depends on Interface A, the abstraction.
>2. It inverted the dependency that existed from Object A to Object B into Object B being dependent on the abstraction (Interface A).

```Java
class LightBulb {
	public void turnOn() {
		System.out.println("light bulb turn on...");
	}
	
	public void turnOff() {
		System.out.println("light bulb turn off...");
	}
}

class ElectricPowerSwitch {
	LightBulb light;
	boolean isOn;
	public Switch(LightBulb light) {
		this.light = light;
		isOn = false;
	}
	
	public void press() {
		if (isOn) {
			light.turnOff();
			isOn = false;
		}
		else {
			light.turnOn();
			isOn = true;
		}
	}
}
```
Our switch is now ready for use to turn on and off the light bulb. But the mistake we did is apparent. Our high-level ElectricPowerSwitch class is directly dependent on the low-level LightBulb class. if you see in the code, the LightBulb class is hardcoded in ElectricPowerSwitch. But, a switch should not be tied to a bulb. It should be able to turn on and off other appliances and devices too, say a fan, an AC, or the entire lightning system of an amusement park. Now, imagine the modifications we will require in the ElectricPowerSwitch class each time we add a new appliance or device. We can conclude that our design is flawed and we need to revisit it by following the Dependency Inversion Principle.
- Following the Dependency Inversion Principle
```Java
public interface Switchable {
	public void turnOn();
	public void turnOff();
}
public class Fan implements Switchable {	
	@Override
	public void turnOn() {
		System.out.println("Fan: turn on...");
	}

	@Override
	public void turnOff() {
		System.out.println("Fan: turn off...");
	}
}
public class LightBulb implements Switchable {
	@Override
	public void turnOn() {
		System.out.println("LightBulb: turn on...");
	}

	@Override
	public void turnOff() {
		System.out.println("LightBulb: turn off...");
	}
}
public class ElectricPowerSwitch {
	Switchable lightSource;
	boolean isOn;
	
	public ElectricPowerSwitch(Switchable lightSource) {
		this.lightSource = lightSource;
		this.isOn = false;
	}
	
	public void press() {
		if (isOn) {
			lightSource.turnOff();
			isOn = false;
		}
		else {
			lightSource.turnOn();
			isOn = true;	
		}
	}
}
```
- Dependency Inversion Principle and the Spring Framework
You may think the Dependency Inversion Principle is related to Dependency Injection as it applies to the Spring Framework, and you would be correct. Uncle Bob Martin coined this concept of Dependency Inversion before Martin Fowler coined the term Dependency Injection. The two concepts are highly related.** Dependency Inversion is more focused on the structure of your code, its focus is keeping your code loosely coupled. On the other hand, Dependency Injection is how the code functionally works.** When programming with the Spring Framework, Spring is using Dependency Injection to assemble your application. Dependency Inversion is what decouples your code so Spring can use Dependency Injection at run time.