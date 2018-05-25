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
Let’s begin with a short summary of what the Open/Closed Principle is. It’s a principle for object oriented design first described by Bertrand Meyer that says that “_software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification_”.\
开闭原则是说
