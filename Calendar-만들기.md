# 프로젝트 셋업
* 이전 강좌를 참고하여 개발환경을 세팅한다.
* 깃헙에 코딩 올리고 내리는거 다시 한번 숙지할 것.
* 동영상을 보고 따라 하는 것은 의미가 없고, 다 해결하고 나서 영상을 볼 것.
# println 사용해서 출력하기
* Ctrl + Shift + f 키는 자동 정렬 기능
* 아래와 같이 println 을 이용하여 풀력하여라.
```
일   월   화   수   목   금  토
--------------------
1  2  3  4  5  6  7
8  9  10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
```
## 정답
```
public class Calendar {

	public static void main(String[] args) {

		System.out.println("일   월   화   수   목   금  토");
		System.out.println("--------------------");
		System.out.println("1  2  3  4  5  6  7");
		System.out.println("8  9  10 11 12 13 14");
		System.out.println("15 16 17 18 19 20 21");
		System.out.println("22 23 24 25 26 27 28");

	}
}
```
# 입력받은 숫자의 합을 구하는 프로그램을 작성하기
* 변수를 사용할 수 있다.
* Scanner와 println()를 사용할 수 있다.
* 이해가 안 되는 내용도 넘어갈 수 있다.
## 요구사항
* 키보드로 입력받은 두 숫자의 합을 구한다.
* 입력 및 출력 예시
## 힌트
* scanner 를 사용할 때는 import를 쓴다.
* 두 수를 입력해야 할 때는 int a, b ; 로 선언해준다.
* scanner 는 입력을 쉽게하기 위해 도와주는건데 키보드에서 입력할 때는 system.in 쓴다. 이해하려하지마라 어차피 지금 안된다.
* 키보드에서 입력받은걸 처음에는 String(문자열) 변수에 넣는다.
* 형변환은 Integer.parsein 구문 기억해두자.
* 문을 열고나면 반드시 문을 닫자.
* Warning이 있는 코드는 깔끔한 코드가 아니다.
```
두 수를 입력하세요.
5 10 (엔터)
두 수의 합은 15입니다.
```
## 정답
```
import java.util.Scanner;
// Ctrl + shift + n

public class summ {

	public static void main(String[] args) {
		//입력 : 키보드로 두수의 입력을 받는다.
		//출력 : 화면에 두수의 합을 출력한다.
		int a,b;
		// 두수를 입력해야 하니까 int a, b 를 입력한다.
		System.out.println("두 수를 입력하세요.");
		Scanner scanner = new Scanner(System.in);
		//scanner는 입력을 쉽게하기 위해 도와주는건데 키보드에서 입력하는건 System.in 모르더라도 넘어가자
		String s1, s2;
		s1 = scanner.next();
		s2 = scanner.next();
		//키보드에 입력받은걸 string (문자열) 변수에 입력한다.
		System.out.println(s1 + ","+ s2);
		a = Integer.parseInt(s1);
		b = Integer.parseInt(s2);
		System.out.println(a+","+b);
		int c = a + b;
		System.out.println("두수의 합은" +c + "입니다.");
		System.out.println(a+b);
		System.out.println("두수의 합은" + (a+b)+"이다.");
		System.out.printf("두수의 합은 %d 입니다.", a+b);
		System.out.printf("%d 와 %d의 합은 %d 입니다.",a,b, a + b);
		scanner.close();
		//문을 열고나면 반드시 습관적으로 문을 닫자. 	
		//warning 이 있는 코드는 깔끔한 코드가 아니다.
		}

}
```