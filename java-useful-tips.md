### 常用的Java方法
- **Java数组初始化和打印**
```Java
char[] arrInt = new char[15];
Arrays.fill(arrInt, 't');
System.out.println(Arrays.toString(arrInt));
```
***
- **Default / Initial Value**\
In Java Language Specification the **Default / Initial** Value for any Object can be given as Follows [reference link](https://stackoverflow.com/questions/2154251/any-shortcut-to-initialize-all-array-elements-to-zero?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa).\
\
For type **byte**, the **default value** is **zero**, that is, the value of (byte) is **0**.\
\
For type **short**, the **default value** is **zero**, that is, the value of (short) is **0**.\
\
For type **int**, the **default value** is **zero**, that is, **0**.\
\
For type **long**, the **default value** is **zero**, that is, **0L**.\
\
For type **float**, the **default value** is **positive zero**, that is, **0.0f**.\
\
For type **double**, the **default value** is **positive zero**, that is, **0.0d**.\
\
For type **char**, the **default value** is the **null **character, that is, **'\u0000'**.\
\
For type **boolean**, the **default value** is **false**.\
\
For **all reference types**, the default value is **null**.
***
- 判断一个字符串是否包含重复字符
```Java
static boolean isUniqueChar(String input) {
	boolean char_set[] = new boolean[256];
	for (int i = 0; i < input.length(); i++) {
		int val = input.charAt(i);
		if (char_set[val])
			return false;
		char_set[val] = true;
	}
	return true;
}
```
***
- 遍历一个字符串的所有字符
    - 方法1
    ```Java
    String s = "xyz";
    for(int i = 0; i < s.length(); i++)
    {
       char c = s.charAt(i);
    }
    ```
    - 方法2
    ```Java
    for (char ch: "xyz".toCharArray()) {
    }
    ```
***
- Java和C语言字符串的不同\
String对象中是可以包含'\0'字符的。不像C语言若char[]中包含'\0'则打印不出来。
```C
char c1[] = {'1', '2', '\0', '3'};
printf("%s", c1); 
/* 结果
 * 12
 */
```
```Java
char [] tempCha = {'1', '2', '\0', '3'};
System.out.println(tempCha);
/* 结果
 * 12 3
 */
```


