### 문자 기반 Stream 클래스
* byte 기반 Stream은 1byte 단위로 입/출력 동작을 수행하지만   
한글의 경우 2byte이기 때문에 byte 단위 처리시 글자가 깨질 수 있다.
* 이러한 문제점을 없애기 위해 자바에서는 문자나 문자열을 다룰 때 유니코드 방식을 제공하고 있다.
* 유니코드를 사용하는 입/출력 클래스를 Reader와 Writer라고 부르며   
이들을 사용하면 자동으로 유니코드화 되므로 한글 같은 2byte 문자도 정상적으로 처리할 수 있다.

#### Writer 클래스
* 이 클래스는 텍스트 파일을 프로그램으로 쓸 때 사용하는 문자 기반 스트림이다.

```
package api.io.rw03;

import java.io.FileWriter;

public class FileWriterEx {

	public static void main(String[] args) {
		
		/*
		 * 문자를 써서 저장할 때, 사용하는 클래스 FileWrite
		 * 기본적으로 2byte 단위로 문자를 읽고 쓰기 때문에 문자쓰기에 적합.
		 * 
		 */
		
		FileWriter fw = null;
		
		try {
			fw = new FileWriter("C:\\Users\\woohyun\\Desktop\\programming\\course\\java\\file\\test.txt");
			
			String str = "아...어렵다...라고 생각하고 계시죠?\r\n아 집에 가고 싶다."; // \n은 줄바꿈, \r 캐리지리턴(글자를 처음으로)
			
			fw.write(str); // write 메서드는 문자열 자체를 받아준다. 
			
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			try {
				fw.close();
			} catch (Exception e2) {
				
			}
		}
		
	}
}

```

#### Reader 클래스
* 이 클래스는 텍스트 파일을 프로그램으로 읽을 때 사용하는 문자 기반 스트림이다.
* 그림, 오디오, 비디오등의 파일은 읽거나 쓸 수 없다.

```
package api.io.rw03;

import java.io.FileReader;

public class FlieReaderEx {

	public static void main(String[] args) {
	
		/*
		 * 문자기반으로 읽어들이는 클래스 FlieReader
		 * 2byte단위로 읽어들이기 때문에 문자를 읽기에 적합하다.
		 */
		
		FileReader fr = null;
		
		try {
			
			fr = new FileReader("C:\\Users\\woohyun\\Desktop\\programming\\course\\java\\file\\test.txt");
			
			while(true) {
				int result = fr.read();
				if(result == -1) break;
				System.out.print((char)result);
			}
			
		} catch (Exception e) {
			
		} finally {
			try {
				fr.close();
			} catch (Exception e2) {
				
			}
		}
	}
	
	
}

```