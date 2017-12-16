# 프로젝트 셋업
* 이전 강좌를 참고하여 개발환경을 세팅한다.
* 깃헙에 코딩 올리고 내리는거 다시 한번 숙지할 것.
* 동영상을 보고 따라 하는 것은 의미가 없고, 다 해결하고 나서 영상을 볼 것.
# println 사용해서 출력하기
* Ctrl + Shift + f 키는 자동 정렬 기능
# println 이용하여 출력하기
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