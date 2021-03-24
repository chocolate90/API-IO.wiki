### Byte 기반 Stream

#### OutputStream

* OutputStream은 byte 기반 출력 스트림의 최상위 클래스로 추상 클래스이다.

#### OutputStream 주요 메서드
1. write(byte b): 출력 스트림으로 1byte를 내보낸다.
2. write(byte[] b): 출력 스트림으로 주어진 byte 배열 b의 모든 byte들을 내보낸다.

```
package api.io.stream01;

import java.io.FileOutputStream;
import java.util.Scanner;

public class OutputStreamEx01 {

	public static void main(String[] args) {
		
		/*
		 * OutputStream은 byte(1바이트) 기반 출력 스트림
		 * 1. FileOutputStream은 파일을 쓸 때 사용하는 클래스다.
		 * 2. 생성자 매개값으로 파일을 쓸 파일명 포함, 전체 경로를 지정한다.
		 * 3. io패키지는 모든 클래스가 throws키워드가 있기 때문에 try~catch를 함께 써야 한다.
		 */
		
		Scanner scan = new Scanner(System.in);
		
		System.out.print("파일명>");
		String name = scan.next();
		
		FileOutputStream fos = null;
		try {
			fos = new FileOutputStream("C:\\Users\\woohyun\\Desktop\\programming\\course\\java\\file\\" + name + ".txt");
			
			System.out.println("문장을 입력해 주세요>");
			scan.nextLine(); // next() 다음에 nextLine()을 쓰려고 할 때 그냥 넘어가 버리는 문제
			String str = scan.nextLine(); // 입력받을 문장
			
			byte[] arr = str.getBytes(); // 문자열을 byte데이터로 변경해주는 기능
			
			fos.write(arr); // 파일을 바이트 단위로 써내림
			
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			try {
				fos.close();
				scan.close();
			} catch (Exception e) {
				e.printStackTrace();
			}
		}
	}
}

```

#### InputStream

* InputStream은 byte 기반 입력 스트림의 최상위 클래스로 추상 클래스이다.

#### InputStream 사용방법
* InputStream (추상)클래스를 이용해서 객체를 만들고 하위 클래스로 구현시킨다.
* 한글의 경우 2byte이기 때문에 한글이 깨지는 현상이 발생한다.

#### InputStream 클래스 주요 메서드
1. read(): 입력 스트림으로 1byte를 읽고 읽은 byte를 리턴
2. read(byte[] b) : 입력 스트림으로부터 읽은 byte들을 매개값으로 주어진 배열에 저장하고   
실제로 읽은 byte 수를 리턴
3. close(): 스트림을 더 이상 사용하지 않을 경우 사용한 시스템 자원을 풀어준다.

```
package api.io.stream01;

import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.util.Arrays;

public class InputStreamEx01 {

	public static void main(String[] args) {

		/*
		 * 1. 파일을 byte 단위로 읽을 때 사용하는 클래스 FileInputStream 클래스
		 * 2. 생성자 매개변수로 읽어들일 파일의 전체 경로
		 */

		FileInputStream fis = null;
		try {

			fis = new FileInputStream("C:\\Users\\woohyun\\Desktop\\programming\\course\\java\\file\\test.txt");

			// 1 byte 단위로 읽기

//			while(true) {
//				
//				int result = fis.read();
//				if(result == -1) break;
//				System.out.print((char)result);
//			}

			byte[] arr = new byte[100]; // 
			int result = fis.read(arr); // 읽어들인 바이트의 크기를 반환
			
			System.out.println(Arrays.toString(arr));
			
			int i = 0;
			while(true) {
				
				if(arr[i] == 0) break;
				System.out.print((char)arr[i]);
				i++;
			}

		} catch (Exception e) {

			e.printStackTrace();
		} finally {
			try {
				fis.close();
			} catch (Exception e2) {

			}
		}
	}
}

```