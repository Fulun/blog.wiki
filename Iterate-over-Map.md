### 常见的多种遍历方法 [Reference](https://stackoverflow.com/questions/46898/how-to-efficiently-iterate-over-each-entry-in-a-map?page=1&tab=votes#tab-top) [Ref2](http://www.baeldung.com/java-iterate-map)
```Java
public static void main(String[] args) {
	Map<Integer, String> myMap = new HashMap<Integer, String>();
	myMap.put(1, "wfl");
	myMap.put(2, "gf");
	myMap.put(3, "zq");
}
```
- Map 可以直接打印
```Java
System.out.println(myMap); //{1=wfl, 2=gf, 3=zq}
```
- Using **foreach** and **Map.Entry**
```Java
for (Map.Entry<Integer, String> pair : myMap.entrySet()) {
	System.out.println("key:" + pair.getKey() + " value:" + pair.getValue());
}
```
- Using **iterator** and **Map.Entry**
```Java
Iterator<Map.Entry<Integer, String>> iter = myMap.entrySet().iterator();
while (iter.hasNext()) {
	Map.Entry<Integer, String> pair = iter.next();
	System.out.println("key:" + pair.getKey() + " value:" + pair.getValue());
}
```
- Using **Lambdas** of Java 8
```Java
myMap.forEach((k, v) -> System.out.println("key:" + k + " value:" + v));
```
- Using **keySet** and **iterator**
```Java
Iterator<Integer> it = myMap.keySet().iterator();
while (it.hasNext()) {
	Integer key = (Integer) it.next();
	System.out.println("key:" + key + " value:" + myMap.get(key));
}
```
- Using **keySet** and **foreach**
```Java
for (Integer key : myMap.keySet()) {
	System.out.println("key:" + key + " value:" + myMap.get(key));
}
```
- Using the Java 8 **Stream API** [扩展阅读](http://www.baeldung.com/java-8-streams)
```Java
myMap.entrySet().stream().forEach(e -> System.out.println("key:" + e.getKey() + " value:" + e.getValue()));
//or
myMap.keySet().stream().forEach(e -> System.out.println("key:" + e  + " value:" + myMap.get(e)));
```
***
- 也可用apche三方的collection库 [Reference](https://www.tutorialspoint.com/commons_collections/commons_collections_mapiterator.htm)
```Java
import org.apache.commons.collections4.IterableMap;
import org.apache.commons.collections4.MapIterator;
import org.apache.commons.collections4.map.HashedMap;

public class ApacheMapTest {
	public static void main(String[] args) {
		IterableMap<Integer, String> apacheMap = new HashedMap<>();
		apacheMap.put(1, "wfl");
		apacheMap.put(2, "zq");
		apacheMap.put(3, "gf");
		MapIterator<Integer, String> mapIterator = apacheMap.mapIterator();
		while (mapIterator.hasNext()) {
			Integer key = mapIterator.next(); //直接获取到的就是key值
			String value = mapIterator.getValue(); //直接获取到的就是next的value值
			System.out.println("key:" + key + " value:" + value);
		}
	}
}/*
key:2 value:zq
key:1 value:wfl
key:3 value:gf
*///~
```
***
- 只遍历值
```Java
for(String str : myMap.values())
{
	System.out.println(str);
}
//or
Iterator<String> ite = myMap.values().iterator();
while (ite.hasNext()) {
	String string = (String) ite.next();
	System.out.println(string);
}
```