### 常用的Java方法
- Java数组初始化和打印
```Java
char[] arrInt = new char[15];
Arrays.fill(arrInt, 't');
System.out.println(Arrays.toString(arrInt));
```
***
- Default / Initial Value\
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
