### There are 4 ways you can iterate through List
* For Loop
* Advanced For Loop
* Iterator
* Collections's stream() util(Java 8)
```Java
/*
 * learn from
 * https://crunchify.com/how-to-iterate-through-java-list-4-way-to-iterate-through-loop/
 */
public class ListLoop {
	public static void main(String[] args) {
		List<String> lists = new LinkedList<String>();
		lists.add("wang");
		lists.add("zhang");
		lists.add("li");
		lists.add("zhao");
		
		//For Loop
		System.out.println("==> For loop example..");
		for (int i = 0; i < lists.size(); i++)
		{
			System.out.println(lists.get(i));
		}
		
		//Advanced For Loop
		System.out.println("\n==> Advanced for loop example..");
		for (String str : lists)
		{
			System.out.println(str);
		}
		
		//Iterate via "iterator loop"
		System.out.println("\n==> Iterator Example...");
		Iterator<String> iter = lists.iterator();
		while (iter.hasNext())
		{
			System.out.println(iter.next());
		}
		
		/*
		 * collection stream() util: Returns a sequential Stream 
		 * with this collection as its source
		 */
		System.out.println("\n==> collection stream() util...");
		lists.forEach((temp) ->{
			System.out.println(temp);
		});
	}
}
```
