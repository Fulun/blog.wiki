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
