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








