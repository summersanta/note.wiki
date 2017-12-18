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
# 입력받은 월의 최대 일수 출력하기
* 변수를 사용할 수 있다.
* if를 사용할 수 있따.
* 배열을 사용해본다.
## 요구사항
* 월을 입력하면 그 달이 몇일로 구성되어 있는지 출력하는 프로그램 작성하기
* 입력결과 예시
```
달을 입력하세요.
3 (엔터)
3월은 31일까지 있습니다.
```
## 정답 1
```
import java.util.Scanner;


public class Calendar2 {

	public static void main(String[] args) {
		// 숫자를 입력받아 해당하는 달의 최대 일 수를 출력하는 프로그램
		Scanner scanner = new Scanner(System.in);
		System.out.println("달을 입력하세요");
		int month = scanner.nextInt();
		//한꺼번에?? 한큐에 처리??
		int[] maxDays = {31,28,31,30,31,30,31,31,30,31,30,31};
		System.out.printf("%d월은 %d일까지 있습니다. \n",month,maxDays[month-1]);
		scanner.close();
		}

}
```
## 정답 2
* 클래스 메소드를 이용한 방법
```
import java.util.Scanner;

public class Calendar2{
	private static final int[] MAX_DAYS = {31,28,31,30,31,30,31,31,30,31,30,31};
	public int getMaxDaysOfMonth(int month) {
		return MAX_DAYS[month -1];
	}
//함수? 
	public void printsampleCalendar() {
		System.out.println("일   월   화   수   목   금  토");
		System.out.println("--------------------");
		System.out.println("1  2  3  4  5  6  7");
		System.out.println("8  9  10 11 12 13 14");
		System.out.println("15 16 17 18 19 20 21");
		System.out.println("22 23 24 25 26 27 28");
	}
	
	public static void main(String[] args) {
		
		// 숫자를 입력받아 해당하는 달의 최대 일 수를 출력하는 프로그램
		Scanner scanner = new Scanner(System.in);
		Calendar2 cal = new Calendar2();
		//class 호출?!
		System.out.println("달을 입력하세요");
		int month = scanner.nextInt();
		//한꺼번에?? 한큐에 처리??
	
		System.out.printf("%d월은 %d일까지 있습니다. \n",month,cal.getMaxDaysOfMonth(month));
		cal.printsampleCalendar();
		scanner.close();
		
	}
}
```
# 반복 입력 가능하도록 프로그램 변경하기
* 반복문을 사용해 본다.
* for 문과 while 문의 차이점에 대해 생각해 본다.
## 요구사항
* 월을 입력하면 그 달이 몇일로 구성되어 있는지 출력하는 프로그램 작성하기
* 원하는 입력횟수를 먼저 입력받는다
* 입력 및 출력예시
* 횟수를 모를때는 while, 잘 알때는 for가 좋다.
```
반복횟수를 입력하세요.
3 (엔터)

월을 입력하세요.
1
2
3

1월은 31일까지 있습니다.
2월은 28일까지 있습니다.
3월은 31일까지 있습니다.
```
## 정답
```
import java.util.Scanner;

public class Calendar2 {
	private static final int[] MAX_DAYS = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

	public int getMaxDaysOfMonth(int month) {

		return MAX_DAYS[month - 1];
	}

	// 함수?
	public void printsampleCalendar() {
		System.out.println("일   월   화   수   목   금  토");
		System.out.println("--------------------");
		System.out.println("1  2  3  4  5  6  7");
		System.out.println("8  9  10 11 12 13 14");
		System.out.println("15 16 17 18 19 20 21");
		System.out.println("22 23 24 25 26 27 28");
	}

	public static void main(String[] args) {

		// 숫자를 입력받아 해당하는 달의 최대 일 수를 출력하는 프로그램
		Scanner scanner = new Scanner(System.in);
		Calendar2 cal = new Calendar2();
		// class 호출?!
		System.out.println("반복횟수를 입력하세요.");
		int repeat = scanner.nextInt();
		
		for (int i = 0; i < repeat; i++) {
			System.out.println("달을 입력하세요");
			int month = scanner.nextInt();
			// 한꺼번에?? 한큐에 처리??

			System.out.printf("%d월은 %d일까지 있습니다. \n", month, cal.getMaxDaysOfMonth(month));
			//cal.printsampleCalendar();
			
		}
		System.out.println("bye~");
		scanner.close();

	}
}
```
# 종료 조건을 이용해 반복하기
* if를 사용한다.
* 반복문을 사용한다.
## 요구사항
* 전 단계와 비슷하게 반복입력을 받을 수 있게 구현한다.
* 입력하는 곳 앞에 **프롬프트**를 출력한다.
* **-1일 입력받을 경우 프로그램을 종료한다.**
* 입력 및 출력 예시
```
월을 입력하세요.
> 3
3월은 31일까지 있습니다.
월을 입력하세요.
> 2
2월은 28일까지 있습니다.
월을 입력하세요.
> -1
Have a nice day!
```
## 정답
```
import java.util.Scanner;

public class Calendar2 {
	private static final int[] MAX_DAYS = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

	public int getMaxDaysOfMonth(int month) {

		return MAX_DAYS[month - 1];
	}

	// 함수?
	public void printsampleCalendar() {
		System.out.println("일   월   화   수   목   금  토");
		System.out.println("--------------------");
		System.out.println("1  2  3  4  5  6  7");
		System.out.println("8  9  10 11 12 13 14");
		System.out.println("15 16 17 18 19 20 21");
		System.out.println("22 23 24 25 26 27 28");
	}

	public static void main(String[] args) {

		// 숫자를 입력받아 해당하는 달의 최대 일 수를 출력하는 프로그램
	String PROMPT = "cal> ";
		Scanner scanner = new Scanner(System.in);
		Calendar2 cal = new Calendar2();
		// class 호출?!
	
	
		int month = 1;
		
		while (true) {
			System.out.println("달을 입력하세요");
			System.out.print(PROMPT);
			month = scanner.nextInt();
			if (month == -1) {
				break;
			}
			if (month > 12) {
				continue;
			}
			System.out.printf("%d월은 %d일까지 있습니다. \n", month, cal.getMaxDaysOfMonth(month));
			//cal.printsampleCalendar();
			
		}
		System.out.println("bye~");
		scanner.close();

	}
}
```
# 가상의 달력 찍기
* if를 사용한다.
* 반복문을 사용한다.
## 요구사항
* 월을 입력하면 해당월의 달력을 출력한다.
* 달력은 모양은 1단계에서 작성한 모양으로 만든다.
* 1일은 일요일로 정해도 무방하다.
* -1을 입력받기 전까지 반복 입력받는다.
* 프롬프트를 출력한다.
* 입력 및 출력 예시
```
월을 입력하세요.
> 3
일 월 화 수 목 금 토
--------------------
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
29 30 31
월을 입력하세요.
> -1
Bye~
```
* Ctrl + space는 자동완성
## 정답
* Calendar class
```
public class Calendar2 {
	private static final int[] MAX_DAYS = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

	public int getMaxDaysOfMonth(int month) {

		return MAX_DAYS[month - 1];
	}

	/*
	 * 월을 입력하면 해당월의 달력을 출력한다. 
	 * 달력은 모양은 1단계에서 작성한 모양으로 만든다. 
	 * 1일은 일요일로 정해도 무방하다. 
	 * -1을 입력받기 전까지 반복 입력받는다. 
	 * 프롬프트를 출력한다.
	 */
	public void printCalendar(int year, int month) {
		System.out.printf("    <<%4d년%3d월>>\n",year, month);
		//%3d 는 3칸을 차지한다.
		System.out.println(" SU MO TU WE TH FR SA");
		System.out.println("--------------------");
		int maxDay = getMaxDaysOfMonth(month);
		for(int i =1; i<=maxDay; i++) {
			System.out.printf("%3d",i);
		if(i % 7 == 0)
			System.out.println();
			//7번 돌때마다 줄바꾸기 위해서, i를 7로 나누면..
		}
		System.out.println();
		//Ctrl + space 하면 자동완성
//		System.out.println("1  2  3  4  5  6  7");
//		System.out.println("8  9  10 11 12 13 14");
//		System.out.println("15 16 17 18 19 20 21");
//		System.out.println("22 23 24 25 26 27 28");
		//println은 줄바꿈이 포함되어있는데, printf는 줄바꿈이 포함안되어 있따.
	}

	
}
```
* Prompt class
```
import java.util.Scanner;

public class Prompt {

	private final static String PROMPT = "cal> ";

	public void runPrompt() {
		Scanner scanner = new Scanner(System.in);
		Calendar2 cal = new Calendar2();

		int month = 1;

		while (true) {
			System.out.println("달을 입력하세요");
			System.out.print(PROMPT);
			month = scanner.nextInt();
			if (month == -1) {
				break;
			}
			if (month > 12) {
				continue;
			}
			cal.printCalendar(2017, month);

		}
		System.out.println("bye~");
		scanner.close();
	}

	public static void main(String[] args) {
		// 셀 실행
		Prompt p = new Prompt();
		p.runPrompt();

	}
}
```
# 가상 달력 찍기 (2)
* 지난 시간에 이어 윤년의 경우 29일 까지 찍는 로직을 구현해보자.
## 정답
* Calendar class
```
public class Calendar2 {
	private static final int[] MAX_DAYS = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
	private static final int[] LEAP_MAX_DAYS = { 31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

	public boolean isLeapYear(int year) {
		if (year % 4 == 0 && (year % 100 != 0 || year % 400 == 0))
			return true;
		else
			return false;
		// boolean은 일단 false 리턴해주자.
	}

	public int getMaxDaysOfMonth(int year, int month) {
		if (isLeapYear(year)) {
			return LEAP_MAX_DAYS[month - 1];
		} else {
			return MAX_DAYS[month - 1];
		}
	}

	/*
	 * 월을 입력하면 해당월의 달력을 출력한다. 달력은 모양은 1단계에서 작성한 모양으로 만든다. 1일은 일요일로 정해도 무방하다. -1을
	 * 입력받기 전까지 반복 입력받는다. 프롬프트를 출력한다.
	 */
	public void printCalendar(int year, int month) {
		System.out.printf("    <<%4d년%3d월>>\n", year, month);
		// %3d 는 3칸을 차지한다.
		System.out.println(" SU MO TU WE TH FR SA");
		System.out.println("--------------------");

		int maxDay = getMaxDaysOfMonth(year, month);
		for (int i = 1; i <= maxDay; i++) {
			System.out.printf("%3d", i);
			if (i % 7 == 0)
				System.out.println();
			// 7번 돌때마다 줄바꾸기 위해서, i를 7로 나누면..
		}
		System.out.println();
		// Ctrl + space 하면 자동완성
		// System.out.println("1 2 3 4 5 6 7");
		// System.out.println("8 9 10 11 12 13 14");
		// System.out.println("15 16 17 18 19 20 21");
		// System.out.println("22 23 24 25 26 27 28");
		// println은 줄바꿈이 포함되어있는데, printf는 줄바꿈이 포함안되어 있따.
	}

}
```
* Prompt class
```
import java.util.Scanner;

public class Prompt {

	private final static String PROMPT = "cal> ";

	public void runPrompt() {
		Scanner scanner = new Scanner(System.in);
		Calendar2 cal = new Calendar2();

		int month = 1;
		int year = -1;

		while (true) {
			System.out.println("년도를 입력하세요");
			System.out.print("YEAR> ");
			year = scanner.nextInt();
			System.out.println("달을 입력하세요");
			System.out.print("MONTH> ");
			month = scanner.nextInt();
			if (month == -1) {
				break;
			}
			if (month > 12) {
				continue;
			}
			cal.printCalendar(year, month);

		}
		System.out.println("bye~");
		scanner.close();
	}

	public static void main(String[] args) {
		// 셀 실행
		Prompt p = new Prompt();
		p.runPrompt();

	}
}
```
# 더 정교한 달력 찍기
* 프로그램 완성도 높이기
* 복잡한 프로그램 구현 방법 고민해 보기
## 요구사항
* 월을 입력받는다.
* 1일의 요일을 입력받는다.
* 출력한다.
* 입력 및 출력예시
```
년도를 입력하세요.
YEAR> 2017
달을 입력하세요.
MONTH> 3
첫번째 요일을 입력하세요. (SU, MO, WE, TH, FR, SA)
WEEKDAY> WE

    <<2017년  3월>>
 SU MO TU WE TH FR SA
---------------------
           1  2  3  4
  5  6  7  8  9 10 11
  ...
```
## 힌트 및 검색 키워드
* 어떤 방식으로 구현해야 할지 생각이 필요하다.
* 최대한 검색을 하지 말고 직접 구현해 보도록 하자.
* 검색 힌트: 달력 구현하기
## 정답
* calendar class
```
public class Calendar2 {
	private static final int[] MAX_DAYS = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
	private static final int[] LEAP_MAX_DAYS = { 31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

	public boolean isLeapYear(int year) {
		if (year % 4 == 0 && (year % 100 != 0 || year % 400 == 0))
			return true;
		else
			return false;
		// boolean은 일단 false 리턴해주자.
	}

	public int getMaxDaysOfMonth(int year, int month) {
		if (isLeapYear(year)) {
			return LEAP_MAX_DAYS[month - 1];
		} else {
			return MAX_DAYS[month - 1];
		}
	}

	public void printCalendar(int year, int month, int weekday) {
		System.out.printf("    <<%4d년%3d월>>\n", year, month);
		// %3d 는 3칸을 차지한다.
		System.out.println(" SU MO TU WE TH FR SA");
		System.out.println("--------------------");

		// print black space
		for (int i = 0; i < weekday; i++) {
			System.out.print("   ");
		}

		int maxDay = getMaxDaysOfMonth(year, month);
		int count = 7 - weekday;
		int delim = (count < 7) ? count : 0;
		/* 이거랑 똑같은 거다.
		 * if (count <7){
		  delim = count;
		  }else{
		  delim = 0;
		  } 
		 */
		// print first line
		for (int i = 1; i <= count; i++) {
			System.out.printf("%3d", i);
		}
		System.out.println();
		// print from second line to last
		count++;
		for (int i = count; i <= maxDay; i++) {
			System.out.printf("%3d", i);
			if (i % 7 == delim)
				System.out.println();
		}
		System.out.println();
		System.out.println();
	}

}
```
* Prompt class
```
import java.util.Scanner;

public class Prompt {
	/**
	 * 
	 * @param week 요일명
	 * @return 0~6 (0 = sunday, 6= saturday)
	 */

public int parseDay(String week) {
	if (week.equals("su"))
		return 0;
	else if(week.equals("mo"))	return 1;
	else if(week.equals("tu"))	return 2;
	else if(week.equals("we"))	return 3;
	else if(week.equals("th"))	return 4;
	else if(week.equals("fr"))	return 5;
	else if(week.equals("sa"))	return 6;
	else
		return 0;
}
	public void runPrompt() {
		Scanner scanner = new Scanner(System.in);
		Calendar2 cal = new Calendar2();

		int month = 1;
		int year = 2017;
		int weekday = 0;

		while (true) {
			System.out.println("년도를 입력하세요. (exit : -1)");
			System.out.print("YEAR> ");
			year = scanner.nextInt();
			if (year == -1)
				break;
			System.out.println("달을 입력하세요.");
			System.out.print("MONTH> ");
			month = scanner.nextInt();
			System.out.println("첫쨋날의 요일을 입력하세요(su, mo, tu, we, th, fr, sa.");
			String str_weekday = scanner.next();
			weekday = parseDay(str_weekday);
			
			if (month > 12 || month < 1) {
				System.out.println("잘못된 입력입니다.");
				continue;
			}
			cal.printCalendar(year, month, weekday);

		}
		System.out.println("bye~");
		scanner.close();
	}

	public static void main(String[] args) {
		Prompt p = new Prompt();
		p.runPrompt();

	}
}
```
# 진짜 달력 찍기
* 프로그램 완성도 높이기
## 요구사항
* 3단계와 같지만 년도와 월만 입력받는다.
* 요일을 입력받지 않는다.
* 진짜 캘린더에서 나오는 달력과 똑같은 모양의 달력을 출력한다.
* 추가적으로 입력받아야 하는 내용이 있는지 생각해 보자.
* 입력 및 출력 예시
```
년도를 입력하세요.
> 2017
월을 입력하세요.
> 6

2017년 6월
일 월 화 수 목 금 토
       1  2  3
4  5  6  7  8  9 10
11 12 13 14 15 16 17
18 19 20 21 22 23 24
25 26 27 28 29 30

년도를 입력하세요.
> -1
Bye  
```
## 힌트
* 어떤 방식으로 구현해야 할 지 생각이 필요하다.
* 날짜 계산 알고리즘을 공부해서 이해하고 구현한다.
* 최대한 검색을 하지 말고 직접 구현해 보도록 하자.
* 검색 힌트: 그레고리력, 달력 날짜 계산 알고리즘(위키!?)(Zeller 공식 이용 할 수도 있고..)

## 정답
* Calendar 2
```
package honux.calendar;

public class Calendar2 {
	private static final int[] MAX_DAYS = { 0, 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
	private static final int[] LEAP_MAX_DAYS = {0, 31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

	public boolean isLeapYear(int year) {
		if (year % 4 == 0 && (year % 100 != 0 || year % 400 == 0))
			return true;
		else
			return false;
		// boolean은 일단 false 리턴해주자.
	}

	public int getMaxDaysOfMonth(int year, int month) {
		if (isLeapYear(year)) {
			return LEAP_MAX_DAYS[month];
		} else {
			return MAX_DAYS[month];
		}
	}

	public void printCalendar(int year, int month) {
		System.out.printf("    <<%d년 %3d월>>\n", year, month);
		// %3d 는 3칸을 차지한다.
		System.out.println(" SU MO TU WE TH FR SA");
		System.out.println("--------------------");
		// get weekday automatically 검색해보라..

		int weekday = getWeekday(year, month, 1);
		// print black space
		for (int i = 0; i < weekday; i++) {
			System.out.print("   ");
		}

		int maxDay = getMaxDaysOfMonth(year, month);
		int count = 7 - weekday;
		int delim = (count < 7) ? count : 0;
		/*
		 * 이거랑 똑같은 거다. if (count <7){ delim = count; }else{ delim = 0; }
		 */
		// print first line
		for (int i = 1; i <= count; i++) {
			System.out.printf("%3d", i);
		}
		System.out.println();
		// print from second line to last
		count++;
		for (int i = count; i <= maxDay; i++) {
			System.out.printf("%3d", i);
			if (i % 7 == delim)
				System.out.println();
		}
		System.out.println();
		System.out.println();
	}

	private int getWeekday(int year, int month, int day) {
		// 기준 날짜에 요일을 얻어내자. 예를들어 1970년 1월 1일 (컴퓨터 달력 1970년 1월 1일부터 시작함)
		int syear = 1970;
	
		final int STANDARD_WEEKDAY = 3;
		// 1970/Jan/1st = Thursday

		int count = 0;

		for (int i = syear; i < year; i++) {
			int delta = isLeapYear(i) ? 366 : 365;
			count += delta;
		}

		//System.out.println(count);
		for (int i = 1; i < month; i++) {
			int delta = getMaxDaysOfMonth(year, i);
			count += delta;
		}
		
		count += day ;
		
		int weekday = (count + STANDARD_WEEKDAY) % 7 ;
		return weekday;
	}

	// simple test code here
	public static void main(String[]args) {
		Calendar2 c = new Calendar2();
		System.out.println(c.getWeekday(1970, 1, 1) == 3);
		System.out.println(c.getWeekday(1971, 1, 1) == 4);
		System.out.println(c.getWeekday(1972, 1, 1) == 5);
		System.out.println(c.getWeekday(1973, 1, 1) == 0);
		System.out.println(c.getWeekday(1974, 1, 1) == 1);
	}
}

```
* Prompt
```
package honux.calendar;

import java.util.Scanner;

public class Prompt {
	/**
	 * 
	 * @param week 요일명
	 * @return 0~6 (0 = sunday, 6= saturday)
	 */

public int parseDay(String week) {
	if (week.equals("su"))
		return 0;
	else if(week.equals("mo"))	return 1;
	else if(week.equals("tu"))	return 2;
	else if(week.equals("we"))	return 3;
	else if(week.equals("th"))	return 4;
	else if(week.equals("fr"))	return 5;
	else if(week.equals("sa"))	return 6;
	else
		return 0;
}
	public void runPrompt() {
		Scanner scanner = new Scanner(System.in);
		Calendar2 cal = new Calendar2();

		int month = 1;
		int year = 2017;

		while (true) {
			System.out.println("년도를 입력하세요. (exit : -1)");
			System.out.print("YEAR> ");
			year = scanner.nextInt();
			if (year == -1)
				break;
			System.out.println("달을 입력하세요.");
			System.out.print("MONTH> ");
			month = scanner.nextInt();
			
			if (month > 12 || month < 1) {
				System.out.println("잘못된 입력입니다.");
				continue;
			}
			cal.printCalendar(year, month);

		}
		System.out.println("bye~");
		scanner.close();
	}

	public static void main(String[] args) {
		// 셀 실행
		Prompt p = new Prompt();
		p.runPrompt();

	}
}
```


