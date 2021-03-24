### BufferedWriter
* 이 클래스는 텍스트 파일을 프로그램으로 쓸 때 사용하는 문자 기반 스트림이다.
* 데이터를 읽고 버퍼에 저장한 후 한번에 쓰는 형태로 사용되기 때문에 속도가 빠르다.

#### BufferedWriter 사용법
* 생성자의 매개변수(문자 출력 스트림 클래스)를 전달한다.

#### BufferedWriter 주요 메서드
* Writer 클래스와 거의 동일하다.
* flush(): 버퍼를 비운다.
* 버퍼가 가득 찼을 때만 출력을 해내기 때문에 flush()를 호출하여 잔류하는 데이터를 모두 보내야한다.

```
package api.io.buffered04;

import java.io.BufferedWriter;
import java.io.FileWriter;
import java.util.Scanner;

public class BufferedWriterEx {

	public static void main(String[] args) {
		
		Scanner scan = new Scanner(System.in);
		
		FileWriter fw = null;
		BufferedWriter bw = null;
		
		try {
			
//			fw = new FileWriter("C:\\Users\\woohyun\\Desktop\\programming\\course\\java\\file\\test03.txt");
//			bw = new BufferedWriter(fw);
			
			bw = new BufferedWriter(new FileWriter("C:\\Users\\woohyun\\Desktop\\programming\\course\\java\\file\\test03.txt"));
			
			System.out.print("한문장>");
			String str = scan.nextLine();
			System.out.print("두문장>");
			String str1 = scan.nextLine();
			
			bw.write(str + "\r\n" + str1); // 파일을 쓴다.
			bw.flush(); // 버퍼를 비운다.
			
			System.out.println("파일이 정상 출력 되었습니다.");
			
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			
			try {
				bw.close();
				scan.close();
				
			} catch (Exception e2) {
				
			}
			
		}
	}
}

```

### BufferedReader 클래스
* 이 클래스는 텍스트 파일을 프로그램으로 읽을 때 사용하는 문자 기반 스트림이다.
* 데이터를 읽고 버퍼에 저장한후 한번에 읽는 형테로 사용되기 때문에 속도가 빠르다.

#### BufferedReader 사용법
* 생성자의 매개변수(문자 출력 스트림 클래스)를 전달한다.

#### BufferedReader 주요 메서드
* Reader 클래스와 거의 동일
* readLine(): 한 줄을 한꺼번에 읽어 들인다.

```
package api.io.buffered04;

import java.io.BufferedReader;
import java.io.FileReader;
import java.security.cert.TrustAnchor;
import java.util.Arrays;

public class BufferedReaderEx {

	public static void main(String[] args) {
		
		/*
		 * 2byte기반 문자를 읽는, 성능향상 스트림 BufferedReader
		 */
		
		
		FileReader fr = null;
		BufferedReader br = null;
		
		try {
			
//			fr = new FileReader("C:\\Users\\woohyun\\Desktop\\programming\\course\\java\\file\\text03.txt");
//			br = new BufferedReader(fr);
			
			br = new BufferedReader(new FileReader("C:\\Users\\woohyun\\Desktop\\programming\\course\\java\\file\\test03.txt"));

			// BufferedReader는 readLine() 메서드가 있고 한줄을 통째로 읽어들인다.
			/*
			System.out.println(br.readLine());
			System.out.println(br.readLine());
			System.out.println(br.readLine());
			*/
			
			String str;
			while( (str = br.readLine()) != null) {
				System.out.println(str);
			}
			
			
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			try {
				br.close();
			} catch (Exception e2) {
				
			}
		}
		
	}
}

```