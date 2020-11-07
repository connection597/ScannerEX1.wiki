# 백준 1000번 문제 자바
## 두 정수 A와 B를 입력받은 다음, A+B를 출력하는 프로그램을 작성하시오.
### 입력/ 첫째 줄에 A와 B가 주어진다. (0 < A, B < 10)     
### 출력/첫째 줄에 A+B를 출력한다.
package Scanner;

import java.util.Scanner;

public class ScannerEx1 {

	public static void main(String[] args) {
		Scanner in = new Scanner(System.in);
		int a = in.nextInt();
		int b = in.nextInt();
		
		System.out.println(a+b);
		in.close();

	}

}

* Scanner패키지는 java.util패키지가 있다
* Scanner의 첫 단어는 대문자로 쓴다
1. Scanner in = new Scanner(System.in); //객제 생성 in,sean,sx를 주로 쓴다
