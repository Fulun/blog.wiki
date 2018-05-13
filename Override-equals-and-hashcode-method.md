### Override equals and hashCode In Java
_Equals_ and _hashCode_ in Java are two fundamental methods which are declared in **Object** class and part or core Java library.\
_equals()_ method is used to compare Objects for equality while **hashCode** is used to generate an integer code corresponding to that object.\
<br>
Default implementation of **equals()** class provided by _java.lang.Object_ **compares memory location** and only return true if two reference variable is pointing to same memory location i.e. essentially they are the same object.\
<br>
Java recommends to override **equals** and **hashCode** method if equality is going to be defined by logical way or via some business logic.\
<br>
Since **HashMap** and **Hashtable** in Java rely on _**equals()**_ and _**hashCode()**_ method for comparing keys and values.\
<br>
Java provides following rules to override equals method Java. As per(参考) following rule equals method in Java should be:
1. **Reflexive** : Object must be equal to itself.
2. **Symmetric**（对称性） : if _a.equals(b)_ is true then _b.equals(a)_ must be true.
3. **Transitive** : if _a.equals(b)_ is true and _b.equals(c)_ is true then _c.equals(a)_ must be true.
4. **Consistent**(持续性) : multiple invocations of equals() method must return the same value until any of properties are modified. So if two objects are equals in Java they will remain equals until any of their property is modified.
5. **Null comparison** : **comparing any object to null must be false and should not result in _NullPointerException_**. For example _a.equals(null)_ must be false, passing unknown object, which could be null,  to equals in Java is is actually a Java coding best practice to avoid NullPointerException in Java.
    1. a.equals(null) // false 不会抛出空指针异常（NullPointerException）。
    2. a = null; a.equals(null); // 会抛出空指针异常（NullPointerException）。equals左侧不能为null,所有最好先做非空判断。
***
### Equals and hashCode contract in Java
And _equals_ method in Java must follow its contract with _hashcode_ method in Java as stated below.
1. **If two objects are equal by _equals()_ method then there hashcode must be same**.
2. **If two objects are not equal by _equals()_ method then there hashcode could be same or different**.
***
### Why you should always override hashCode when overriding equals
#### What could happen if I only override equals?
Suppose you only override equals but not hashCode. This means that hashCode is inherited from Object. \
**Object.hashCode always tries to return different hash codes for different objects (regardless if they are equal or not)**\
This means that you may end up with different hash codes for two objects that you consider to be **equal**.This in turn causes these two equal objects to end up in different buckets in hash based collections such as **_HashSet_**. This causes such collections to break:
```Java
public class Emplyee {
	String name;
	public Emplyee(String name) {
		this.name = name;
	}
	@Override
	public boolean equals(Object obj) {
		if (this == obj)
			return true;
		if (obj == null)
			return false;
		if (getClass() != obj.getClass())
			return false;
		Emplyee other = (Emplyee) obj;
		if (name == null) {
			if (other.name != null)
				return false;
		} else if (!name.equals(other.name))
			return false;
		return true;
	}

//	@Override
//	public int hashCode() {
//		final int prime = 31;
//		int result = 1;
//		result = prime * result + ((name == null) ? 0 : name.hashCode());
//		return result;
//	}
	
	public static void main(String[] args) {
		Set<Emplyee> employees  = new HashSet<Emplyee>();
		Emplyee employee  = new Emplyee("Fulun");
		Emplyee employe1 = new Emplyee("Fulun");
		employees.add(employee);
		System.out.println(employees.contains(employe1));
		System.out.println("employee.hashCode():  " + employee.hashCode()
		        + "  employee2.hashCode():" + employe1.hashCode()); 
	}
} /*
false
employee.hashCode():  2018699554  employee2.hashCode():1311053135
*///~
```
Collections such as HashMap and HashSet use the hashcode value of an object to determine how the object should be stored in the collection, and the hashcode is used again to help locate the object in the collection.\
Hashing retrieval is a two-step process.
* Find the right bucket (using hashCode())
* Search the bucket for the right element (using equals() )
#### What could happen if I only override hashCode?
This will not break the code as above, but **may degrade performance**.\
Suppose you only override hashCode but not equals.\
This means that you may return the same hash code for two non-equal objects.
* Object.hashCode might do so too, but it does an as good job as possible to avoid it(Object.hashCode尽可能好的避免产生相同的Hash code)

This in turn means that two non-equal objects end up in the same bucket in a hash based collection such as HashSet. This **degrades performance** since objects are not distributed as evenly as possible among the buckets.\
**Put differently**: If you don’t override equals, any two objects will be considered non-equal. **Since Object.hashCode ensures that all objects are distributed as evenly as possible in a hash based collection Object**. hashCode is optimal, and overriding it with anything else will worsen the performance.
***
### Reference
[Why you should always override hashCode when overriding equals](http://programming.guide/java/overriding-hashcode-and-equals.html)\
[Overriding equals() and hashCode() method in Java and Hibernate](https://javarevisited.blogspot.sg/2011/02/how-to-write-equals-method-in-java.html)\
[Why do I need to override the equals and hashCode methods in Java?](https://stackoverflow.com/questions/2265503/why-do-i-need-to-override-the-equals-and-hashcode-methods-in-java)\
[Hashing it out](https://www.ibm.com/developerworks/java/library/j-jtp05273/index.html)\\并发编程的作者写的月刊，大牛啊~




