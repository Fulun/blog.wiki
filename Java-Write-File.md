### Write with BufferedWriter
```Java
public class WriteFileWithBufferWriter {
	public static void main(String[] args) {
		File file = new File("E:/java/writeFile_playGround/1.txt");

		try (FileOutputStream fileOutputStream = new FileOutputStream(file);
				OutputStreamWriter outputStreamWriter = new OutputStreamWriter(
						fileOutputStream, "utf8");
				BufferedWriter bufferedWriter = new BufferedWriter(
						outputStreamWriter);) {
			bufferedWriter.write("helloworld\n");
			bufferedWriter.write("中国人");
		} catch (FileNotFoundException ex) {
			System.out.println(ex);
		} catch (IOException e) {
			System.out.println(e);
		}
	}
}
```
+ 使用了try-resoure-cause的java7 特性。注意不要嵌套，如下所示：原因详见 [link](https://stackoverflow.com/questions/28276423/is-it-necessary-to-close-each-nested-outputstream-and-writer-separately?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)
```Java
try (BufferedWriter bufferedWriter = new BufferedWriter(
				new OutputStreamWriter(new FileOutputStream(file), "utf8"))) 
...
```
+ File对象创建时，文件夹必须存在，文件可以自动创建。
+ 若使用传统的try-catch-finally，最外层只需要放在close中就可以了。例如：bufferedWriter.close()，原因详见 [link](https://stackoverflow.com/questions/28276423/is-it-necessary-to-close-each-nested-outputstream-and-writer-separately?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)
+ 追加内容，只需要一点变更 `fileOutputStream = new FileOutputStream(file, true)`
```Java
	public static void main(String[] args) {
		File file = new File("E:/java/writeFile_playGround/1.txt");

		try (FileOutputStream fileOutputStream = new FileOutputStream(file, true);
				OutputStreamWriter outputStreamWriter = new OutputStreamWriter(
						fileOutputStream, "utf8");
				BufferedWriter bufferedWriter = new BufferedWriter(
						outputStreamWriter)) {
			bufferedWriter.write("helloworld\n");
			bufferedWriter.write("中国");
		} catch (FileNotFoundException ex) {
			System.out.println(ex);
		} catch (IOException e) {
			System.out.println(e);
		}
	}
```

***

### Write wih PrintWriter
```Java
public static void main(String[] args) {
	File file = new File("E:/java/writeFile_playGround/1.txt");
	try (
		FileWriter fileWriter = new FileWriter(file);
		PrintWriter printWriter = new PrintWriter(fileWriter)) {
		printWriter.print("hellowlrd");
		printWriter.println();
		printWriter.printf("%s %d", "china", 1000);
	} catch (IOException exception) {
		System.out.println(exception.getMessage());
	}
}
```
- PrintWriter 这个方法最吊的地方是可以使用格式化字符串输出`printWriter.printf`。
- FileWriter支持apend属性`new FileWriter(file, true)`。
- FileWriter不支持中文字符输入，可以使用如下替代方案。
```Java
OutputStream outputStream = new FileOutputStream(file);
OutputStreamWriter outputStreamWriter = new OutputStreamWriter(outputStream, "utf8");
PrintWriter printWriter = new PrintWriter(outputStreamWriter)
```

***
### Java 7新特性
```Java
//https://stackoverflow.com/questions/2885173/how-do-i-create-a-file-and-write-to-it-in-java
public class WriteFileWithJava7 {
	public static void main(String[] args) {
		Charset utf8 = StandardCharsets.UTF_8;
		List<String> lines = Arrays.asList("1st line", "2nd line中国人");
		byte[] data = {1, 2, 3, 4, 5};

		try {
			System.out.println(Arrays.toString(data));
		    Files.write(Paths.get("E:/java/writeFile_playGround/file1.bin"), data);
		    Files.write(Paths.get("E:/java/writeFile_playGround/file2.bin"), data,
		            StandardOpenOption.CREATE, StandardOpenOption.APPEND); //若不存在则新建，若存在则追加
		    Files.write(Paths.get("E:/java/writeFile_playGround/file3.txt"), "中国".getBytes()); //打印是乱码。
		    Files.write(Paths.get("E:/java/writeFile_playGround/file4.txt"), "中国".getBytes(utf8)); //中文显示OK
		    Files.write(Paths.get("E:/java/writeFile_playGround/file5.txt"), lines, utf8); //List中一个打印一行。
		    Files.write(Paths.get("E:/java/writeFile_playGround/file6.txt"), lines, utf8,
		            StandardOpenOption.CREATE, StandardOpenOption.APPEND); //追加
		} catch (IOException e) {
		    e.printStackTrace();
		}
	}
}
```

***

### 写二进制文件
```Java
public static void main(String[] args) {
	byte[] content = { 1, 2, 3, 4, 5 };
	File file = new File("E:/java/writeFile_playGround/10.txt");
	try (OutputStream outputStream = new FileOutputStream(file)) {
		outputStream.write(content);
	} catch (FileNotFoundException e) {
		System.out.println(e);
	} catch (IOException e) {
		System.out.println(e);
	}
}
```

***

### Write with RandomAccessFile
```Java
public class WriteFilewithRandomAccessFile {
	private final static String path = "C:\\Users\\user\\Desktop\\尝试一下.txt";
	
	public static void main(String[] args) throws IOException {
		 System.out.print("Origin:");
		 readCharsFromFile(path, 0, 100);
		 int offset = 2;
		 System.out.printf("Read with off(%s):", offset);
		 readCharsFromFile(path, offset, 100);
		 int writeOffset =1; 
		 String str = "1235411";
		 writeDataToFile(path, writeOffset, str); //从第几个开始写，会覆盖。
		 System.out.printf("Modify with offset(%s) and insert Str(%s):", writeOffset, str);
		 readCharsFromFile(path, 0, 100);
		 String appendStr = "append呵呵";
		 appendDataToFile(path, appendStr);
		 System.out.printf("with append str(%s):", appendStr);
		 readCharsFromFile(path, 0, 100);
		 restoreFileContent();
	}
	
	private static void restoreFileContent()
	{
		File file = new File(path);

		try (FileOutputStream fileOutputStream = new FileOutputStream(file);
				OutputStreamWriter outputStreamWriter = new OutputStreamWriter(
						fileOutputStream, "utf8");
				BufferedWriter bufferedWriter = new BufferedWriter(
						outputStreamWriter);) {
			bufferedWriter.write("abcdefghigklmn你好吗");
		} catch (FileNotFoundException ex) {
			System.out.println(ex);
		} catch (IOException e) {
			System.out.println(e);
		}
	}
	

	private static void readCharsFromFile(String path, int offset, int size) {
		File file = new File(path);
		try (RandomAccessFile randomAccessFile = new RandomAccessFile(file, "r")) {
			randomAccessFile.seek(offset); //设定从几个开始，第一个是0
			byte[] bytes = new byte[size]; //指定buff的大小。
			randomAccessFile.read(bytes);
			System.out.println(new String(bytes, "utf8"));
		} catch (IOException ex) {
			System.out.println(ex);
		}
	}

	private static void writeDataToFile(String path, int offset,
			String inputString) {
		File file = new File(path);
		try (RandomAccessFile randomAccessFile = new RandomAccessFile(file,
				"rw")) {
			randomAccessFile.seek(offset);
			randomAccessFile.write(inputString.getBytes("utf8"));
		} catch (IOException ex) {
			System.out.println(ex);
		}
	}

	private static void appendDataToFile(String path, String inputString) {
		File file = new File(path);
		try (RandomAccessFile randomAccessFile = new RandomAccessFile(file,
				"rw")) {
			randomAccessFile.seek(file.length());
			randomAccessFile.write(inputString.getBytes("utf8"));
		} catch (IOException ex) {
			System.out.println(ex);
		}
	}
}
//https://www.journaldev.com/921/java-randomaccessfile-example
```
- 若seek在文件内，则写文件会覆盖以前的内容。比如原文件内容"abcedf", seek(0)写文件"hell",则结果为"helldf"。
- seek从0开始，即表示从最开始，第一个字符坐标为0。
