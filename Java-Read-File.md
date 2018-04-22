## Read File
* You can read files using these classes
    * **FileReader** for text files in your system's default encoding (for example, files containing Western European characters on a Western European computer)。
    * **FileInputStream** for binary files and text files that contain 'weird' characters。
* **FileReader** (for text files) should usually be wrapped in a `BufferedFileReader`. This saves up data so you can deal with it a line at a time or whatever instead of character by character (which usually isn't much use)
## Write File
If you want to write files, basically all the same stuff applies, except you'll deal with classes named `FileWriter` with `BufferedFileWriter` for text files, or `FileOutputStream` for binary files.

***

## reading Ordinary Text Files In Java
```Java
public class readFile {
	public static void main(String[] args) {
		File file = new File("C:\\Users\\user\\Desktop\\justtest.docx");
		BufferedReader bufReader = null;
		try {
			FileReader fileReader = new FileReader(file);
			bufReader = new BufferedReader(fileReader);
			String line;
			while ((line = bufReader.readLine()) != null) {
				System.out.println(line);
			}
		} catch (FileNotFoundException e) {
			System.out.println(e.getMessage());
		} catch (IOException e) {
			System.out.println(e.getMessage());
		} finally {
			if (bufReader != null) {
				try {
					bufReader.close();
				} catch (IOException ex) {
					System.out.println(ex.getMessage());
				}
			}
		}
	}
}
```
* Tips:
    * FileReader只能读取普通的text文件，不能读取类似于word文档。
    * 若读取文件的内容中包含中文字符则打印输出为<span style="color:blue">乱码</span>。
* 乱码的问题
    文件内容为中文时，打印输出结果若为乱码，此时需要将`FileReader`替换为可以指定编码格式的`InputStreamReader`。如下所示：
```Java
public class ReadFileByInputStream {
	public static void main(String[] args) {
		File file = new File("C:\\Users\\user\\Desktop\\新建文本文档.txt");
		BufferedReader bufReader = null;
		try {
			InputStream inStream = new FileInputStream(file);
			InputStreamReader inputStreamReader = new InputStreamReader(
					inStream, "utf-8");
			bufReader = new BufferedReader(inputStreamReader);
			String line = null;
			while ((line = bufReader.readLine()) != null) {
				System.out.println(line);
			}
		} catch (FileNotFoundException e) {
			System.out.println(e.getMessage());
		} catch (IOException e) {
			System.out.println(e.getMessage());
		} finally {
			if (bufReader != null) {
				try {
					bufReader.close();
				} catch (IOException ex) {
					System.out.println(ex.getMessage());
				}
			}
		}
	}
}
```
* FileInputStream结合字符数组(读取二进制文件)
```Java
//https://examples.javacodegeeks.com/core-java/io/fileinputstream/read-file-in-byte-array-with-fileinputstream/
public class ReadFileWithByteBuff {
	public static void main(String[] args) {
		File file = new File("C:\\Users\\user\\Desktop\\需要准备的材料.txt");
		FileInputStream fin = null;
		try {
			// create FileInputStream object
			fin = new FileInputStream(file);

			byte fileContent[] = new byte[(int) file.length()];

			// Reads up to certain bytes of data from this input stream into an
			// array of bytes.
			fin.read(fileContent);
			// create string from byte array
			String s = new String(fileContent, "utf8");
			System.out.println("File content: \n" + s);
		} catch (FileNotFoundException e) {
			System.out.println("File not found " + e);
		} catch (IOException ioe) {
			System.out.println("Exception while reading file " + ioe);
		} finally {
			// close the streams using close method
			try {
				if (fin != null) {
					fin.close();
				}
			} catch (IOException ioe) {
				System.out.println("Error while closing stream: " + ioe);
			}
		}
	}
}
```
* 注意String对象可以加上编码格式，从而避免中文乱码。

***
* 一个一个字符从文件读取（读取二进制文件）
```Java
//https://www.mkyong.com/java/how-to-read-file-in-java-fileinputstream/
public class ReadFileOneByteByOneByte {
	public static void main(String[] args) {

		File file = new File("C:\\Users\\user\\Desktop\\新建文本文档.txt");
		FileInputStream fis = null;
		try {
			fis = new FileInputStream(file);

			System.out.println("Total file size to read (in bytes) : "
					+ fis.available());
			int content;
			while ((content = fis.read()) != -1) {
				// convert to char and display it
				System.out.print((char) content);
			}
		} catch (IOException e) {
			System.out.println(e.getMessage());
		} finally {
			try {
				if (fis != null)
					fis.close();
			} catch (IOException ex) {
				System.out.println(ex.getMessage());
			}
		}
	}
}
```
- 缺点：中文字符直接打印将出现乱码，因为中文字由多个字符构成。我们可以先保存为byte数组，然后再通过new String转换。如下所示：
```Java
public class ReadFileOneByteByOneByte {
	public static void main(String[] args) {

		File file = new File("C:\\Users\\user\\Desktop\\新建文本文档.txt");
		FileInputStream fis = null;
		try {
			fis = new FileInputStream(file);

			System.out.println("Total file size to read (in bytes) : "
					+ fis.available());
			int content;
			List<Byte> arrayList = new ArrayList<Byte>();
			while ((content = fis.read()) != -1) {
				arrayList.add((byte) content);
			}
			// Byte to byte
			byte[] contents = new byte[arrayList.size()];
			int i = 0;
			for (Byte b : arrayList) {
				contents[i++] = b.byteValue();
			}
			System.out.println(new String(contents, "utf8"));
		} catch (IOException e) {
			System.out.println(e.getMessage());
		} finally {
			try {
				if (fis != null)
					fis.close();
			} catch (IOException ex) {
				System.out.println(ex.getMessage());
			}
		}
	}
}
```
- JDK新特性：try resource close减少代码量，不用关闭流了。
```Java
public static void main(String[] args) {
	File file = new File("C:\\Users\\user\\Desktop\\新建文本文档.txt");
	try (FileInputStream fis = new FileInputStream(file)) {
		System.out.println("Total file size to read (in bytes) : "
				+ fis.available());

		int content;
		while ((content = fis.read()) != -1) {
			// convert to char and display it
			System.out.print((char) content);
		}

	} catch (IOException e) {
		System.out.println(e.getMessage());
	}
}
```

***

* (**推荐**)使用Scanner
```Java
public static void main(String[] args) {
	File file = new File("C:\\Users\\user\\Desktop\\需要准备的材料.txt");
	try(Scanner scanner = new Scanner(file, StandardCharsets.UTF_8.name()))
	{
		while (scanner.hasNextLine())
		{
			System.out.println(scanner.nextLine());
		}
	}
	catch (FileNotFoundException e)
	{
		System.out.println(e.getMessage());
	}
}
```
- 推荐理由 ： 构造函数中可以直接指定编码格式。
    - `Scanner(File source, String charsetName)` 或者 `Scanner(InputStream source, String charsetName)` [link](https://docs.oracle.com/javase/7/docs/api/java/util/Scanner.html)
    - 字符集常量StandardCharsets.UTF_8.name() [reference](https://docs.oracle.com/javase/7/docs/api/java/nio/charset/Charset.html)

***

- 所有文件内容读入一个List中
```Java
public static void main(String[] args) {
	try {
		List<String> contents = Files.readAllLines(
				Paths.get("C:\\Users\\user\\Desktop\\需要准备的材料.txt"),
				StandardCharsets.UTF_8);
		contents.forEach(temp -> {
			System.out.println(temp);
		});
	} catch (IOException e) {
		System.out.println(e); //打印e.Message()只打印后半段，看不到什么具体是什么异常。
	}
}
```
    - 使用了工具类`java.nio.file.Paths`和`java.nio.file.Files`
***
- 使用RandomAccessFile类
```Java
//https://www.journaldev.com/709/java-read-file-line-by-line#java-read-file-line-by-line-using-bufferedreader
public static void main(String[] args) {
	File file = new File("C:\\Users\\user\\Desktop\\需要准备的材.txt");
	try (RandomAccessFile randomAccessFile = new RandomAccessFile(file, "r")) {
		String str = null;
		while ((str = randomAccessFile.readLine()) != null) {
			str = new String(str.getBytes("ISO-8859-1"), "utf8");
			System.out.println(str);
		}
	} catch (IOException e) {
		System.out.println(e);
	}
}
```
* 这个类不能制定编码格式，我们可以这样转换`str = new String(str.getBytes("ISO-8859-1"), "utf8")`
    - [link](https://stackoverflow.com/questions/9964892/how-to-read-utf8-encoded-file-using-randomaccessfile?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa) Could you explain why String UTF8 = new String(Line.getBytes("UTF-8"), "UTF-8"); isn't working?
    - getBytes("UTF-8") will transform the internal byte array. ISO-8859-1 is "raw" encoding.

   
